# Design — Atención al cliente para taller mecánico (MVP)

> Documento de **arquitectura técnica** siguiendo Spec Driven Development.
> Responde a **CÓMO** se construye lo definido en `requirements.md`.
> NO contiene tareas de implementación — eso corresponde a `tasks.md`.

---

## 1. Stack tecnológico

| Capa | Tecnología | Justificación |
|---|---|---|
| **Frontend** | React 19 + TanStack Start v1 + Vite 7 | SSR para portal del cliente (carga rápida en 4G) y rutas tipadas. |
| **Estilos** | Tailwind CSS v4 + shadcn/ui | Sistema de design tokens en `src/styles.css` (oklch). |
| **Backend** | Lovable Cloud (Postgres + Auth + Storage + Server Functions) | Cero setup. Auth, RLS y persistencia integrados. |
| **LLM (chat + presupuestos)** | **OpenRouter** (API propia, key como secret) | Acceso unificado a múltiples modelos. Control de coste y modelo por uso. |
| **RAG (búsqueda en documentos)** | **Google AI Studio** (Gemini API + embeddings, key como secret) | Embeddings de calidad y ventana de contexto amplia para fichas técnicas, baremos y manuales. |
| **Mensajería al cliente** | WhatsApp asistido vía `wa.me` con texto precargado | Coste cero. Sin API oficial en MVP. |
| **Idioma** | Español de España (único) | i18n diferido a fase 2. |

---

## 2. Arquitectura lógica

```
┌──────────────────────────────────────────────────────────────────┐
│                       FRONTEND (React/TanStack)                  │
├────────────────────────┬────────────────────────┬────────────────┤
│  Portal Cliente        │  Back-office Taller    │  Panel Gerente │
│  (magic link, móvil)   │  (login email/pass)    │  (login)       │
└────────────┬───────────┴────────────┬───────────┴────────┬───────┘
             │                        │                     │
             ▼                        ▼                     ▼
        Server Functions (createServerFn)  +  Server Routes (/api/public/magic/$token)
             │                        │                     │
             ▼                        ▼                     ▼
┌──────────────────────────────────────────────────────────────────┐
│                       LOVABLE CLOUD (Supabase)                   │
│   Postgres + RLS  •  Auth (email/pass)  •  Storage (fotos OR)    │
└──────────────────────────────┬───────────────────────────────────┘
                               │
                ┌──────────────┴───────────────┐
                ▼                              ▼
        OpenRouter API                  Google AI Studio
        (chat + presupuestos)           (embeddings + RAG sobre
        key: OPENROUTER_API_KEY         documentos del taller)
                                        key: GOOGLE_AI_STUDIO_API_KEY
```

**Principios:**
- El **portal del cliente NO requiere sesión Supabase**. Acceso por token de magic link verificado en server function pública.
- El **back-office sí requiere sesión Supabase** con email/contraseña y rol.
- **Toda salida de IA pasa por validación humana** antes de llegar al cliente (requisito de producto).

---

## 3. Modelo de datos

> RLS activo en todas las tablas. Los roles van **siempre** en una tabla aparte (`user_roles`) — nunca en `profiles`.

### 3.1 Enums

```sql
create type app_role as enum ('admin', 'recepcionista', 'mecanico', 'gerente');

create type or_status as enum (
  'recibido',
  'en_diagnostico',
  'presupuesto_enviado',
  'aprobado',
  'en_reparacion',
  'listo_para_recoger',
  'entregado'
);

create type budget_status as enum ('borrador', 'enviado', 'aprobado', 'rechazado');

create type message_sender as enum ('cliente', 'taller', 'sistema');
```

### 3.2 Tablas principales

| Tabla | Propósito | Campos clave |
|---|---|---|
| `profiles` | Datos del usuario interno (recepcionista, mecánico, gerente). FK a `auth.users`. | `id`, `full_name`, `email` |
| `user_roles` | Roles del personal del taller. **Separada por seguridad.** | `user_id`, `role app_role`, UNIQUE(user_id, role) |
| `customers` | Cliente final del taller. No tiene cuenta. | `id`, `full_name`, `phone`, `email?`, `gdpr_consent_at` |
| `vehicles` | Vehículo del cliente. | `id`, `customer_id`, `plate` (UNIQUE), `make`, `model`, `year` |
| `repair_orders` | OR — entidad central. | `id`, `customer_id`, `vehicle_id`, `status or_status`, `entry_motive`, `assigned_to`, `created_at`, `delivered_at` |
| `or_status_history` | Trazabilidad de cambios de estado. | `id`, `or_id`, `from_status`, `to_status`, `changed_by`, `changed_at`, `note` |
| `magic_links` | Tokens para portal del cliente. | `id`, `or_id`, `token` (UNIQUE, 32 bytes random), `expires_at`, `revoked_at?` |
| `budgets` | Presupuesto. Puede haber varios por OR (principal + complementarios). | `id`, `or_id`, `status budget_status`, `total_cents`, `ai_generated boolean`, `created_by`, `sent_at?`, `approved_at?`, `rejected_at?` |
| `budget_lines` | Líneas del presupuesto. | `id`, `budget_id`, `description`, `kind` (`mano_obra`/`recambio`), `quantity`, `unit_price_cents` |
| `messages` | Conversación cliente ↔ taller dentro de la OR. | `id`, `or_id`, `sender message_sender`, `body`, `ai_suggested boolean`, `sent_by?`, `created_at` |
| `ai_drafts` | Borradores generados por IA pendientes de validación humana (presupuestos y respuestas). | `id`, `or_id`, `kind` (`budget`/`reply`), `payload jsonb`, `created_at`, `consumed_at?` |
| `surveys` | Encuesta post-entrega. | `id`, `or_id`, `score` (1-5), `comment`, `created_at` |

### 3.3 Función SECURITY DEFINER para roles

```sql
create or replace function public.has_role(_user_id uuid, _role app_role)
returns boolean language sql stable security definer set search_path = public as $$
  select exists (select 1 from public.user_roles where user_id = _user_id and role = _role)
$$;
```

### 3.4 Política de RLS resumida

| Tabla | SELECT | INSERT/UPDATE |
|---|---|---|
| `profiles` | propio o cualquier autenticado del taller | propio |
| `user_roles` | solo `admin`/`gerente` | solo `admin` |
| `customers`, `vehicles`, `repair_orders`, `budgets`, `budget_lines`, `messages`, `or_status_history`, `surveys` | cualquier rol del taller autenticado | según rol (recepcionista/mecánico/gerente) |
| `magic_links` | solo backend (server functions con `supabaseAdmin`) | solo backend |

> El portal del cliente **no usa RLS** — accede vía server function pública que valida el token y devuelve solo los datos de **esa OR**.

---

## 4. Autenticación y autorización

### 4.1 Personal del taller
- Email + contraseña vía Lovable Cloud Auth.
- Tras login, el rol se carga desde `user_roles` mediante `has_role()`.
- Rutas protegidas con `_authenticated` layout (TanStack) + comprobación de rol en `beforeLoad`.

```
src/routes/
  _authenticated.tsx              # exige sesión
  _authenticated/dashboard.tsx    # cualquier rol
  _authenticated/or.$id.tsx       # recepcionista, mecánico, gerente
  _authenticated/_gerente/        # solo gerente (métricas)
```

### 4.2 Cliente final (magic link)
- Server function al crear OR genera un token aleatorio de 32 bytes (`crypto.randomBytes`) almacenado en `magic_links`.
- URL: `https://<dominio>/c/<token>`.
- Ruta `src/routes/c.$token.tsx` con `loader` que llama a server function `getClientPortalData({ token })`:
  1. Valida token activo y no expirado.
  2. Devuelve OR + vehículo + estado + presupuesto vigente + mensajes.
- **Sin cookies, sin sesión, sin contraseña.** El propio token es la credencial.
- Expiración por defecto: 90 días desde la entrega.

---

## 5. Flujo de mensajería WhatsApp asistido

1. Recepcionista pulsa **"Enviar enlace por WhatsApp"** en la OR.
2. Frontend construye el texto:
   > Hola {nombre}, hemos recibido tu {marca} {modelo} ({matrícula}). Puedes seguir el estado y comunicarte con nosotros aquí: {magic_link}
3. Se abre `https://wa.me/<phone>?text=<encoded>` en nueva pestaña.
4. Recepcionista pulsa enviar **dentro de WhatsApp Web/Desktop del taller**.
5. Se registra en `messages` como `sender='taller'`, `sent_by=<user_id>`, `created_at=now()`.

> **No** se usa la API oficial. **No** hay confirmación de entrega real — se asume enviado al hacer clic.

---

## 6. Integración con IA (OpenRouter + Google AI Studio)

### 6.1 Proveedores y secrets

| Uso | Proveedor | Endpoint | Secret (Lovable Cloud) |
|---|---|---|---|
| Chat asistido + borrador de presupuesto | **OpenRouter** | `https://openrouter.ai/api/v1/chat/completions` (compatible OpenAI) | `OPENROUTER_API_KEY` |
| Embeddings para RAG | **Google AI Studio** | `https://generativelanguage.googleapis.com/v1beta/models/text-embedding-004:embedContent` | `GOOGLE_AI_STUDIO_API_KEY` |
| Generación con contexto RAG (opcional) | **Google AI Studio** (Gemini) | `https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent` | `GOOGLE_AI_STUDIO_API_KEY` |

**Reglas:**
- Las dos claves se almacenan como **secrets de proyecto** (nunca en código ni en el bundle del cliente).
- **Todas las llamadas a estas APIs ocurren en server functions** (`createServerFn`) o server routes — jamás desde el navegador.
- Modelo por defecto en OpenRouter: configurable vía secret `OPENROUTER_MODEL` (ej. `openai/gpt-4o-mini` o `anthropic/claude-3.5-haiku`); fallback hardcoded sensato.

### 6.2 Server functions

```ts
// src/utils/ai.functions.ts
export const generateAIDraft = createServerFn({ method: 'POST' })
  .middleware([requireSupabaseAuth])
  .inputValidator(z.object({
    orId: z.string().uuid(),
    kind: z.enum(['budget', 'reply']),
    context: z.string().max(4000),
  }))
  .handler(async ({ data, context }) => {
    // 1. Cargar OR + historial relevante desde Postgres.
    // 2. (Opcional) Recuperar fragmentos relevantes vía ragSearch() — ver 6.3.
    // 3. Llamar a OpenRouter con prompt específico por kind:
    //      fetch('https://openrouter.ai/api/v1/chat/completions', {
    //        headers: { Authorization: `Bearer ${process.env.OPENROUTER_API_KEY}`,
    //                   'HTTP-Referer': '<dominio>', 'X-Title': 'Taller MVP' },
    //        body: { model, messages, response_format? }
    //      })
    // 4. Guardar resultado en ai_drafts con consumed_at = null.
    // 5. Devolver el borrador para que el asesor lo edite.
  });

export const ragSearch = createServerFn({ method: 'POST' })
  .middleware([requireSupabaseAuth])
  .inputValidator(z.object({ query: z.string().max(1000), topK: z.number().min(1).max(10).default(5) }))
  .handler(async ({ data }) => {
    // 1. Llamar a Google AI Studio (text-embedding-004) con `query` para obtener vector.
    // 2. Búsqueda por similitud (pgvector) en tabla `documents_chunks`.
    // 3. Devolver los topK chunks con su texto y metadatos.
  });
```

**Prompt de presupuesto:** devuelve JSON estructurado con líneas `{description, kind, quantity, unit_price_cents}` (usar `response_format: { type: 'json_object' }` cuando el modelo lo soporte).
**Prompt de respuesta:** devuelve texto plano en español de España, tono cercano y profesional, máximo 3 frases.

### 6.3 RAG con Google AI Studio

- Tabla nueva (extensión `pgvector` en Lovable Cloud):

```sql
create extension if not exists vector;

create table documents (
  id uuid primary key default gen_random_uuid(),
  title text not null,
  source text,                 -- p.ej. 'baremo_2026.pdf'
  uploaded_by uuid references auth.users(id),
  created_at timestamptz default now()
);

create table document_chunks (
  id uuid primary key default gen_random_uuid(),
  document_id uuid references documents(id) on delete cascade,
  chunk_index int not null,
  content text not null,
  embedding vector(768) not null  -- dimensión de text-embedding-004
);

create index on document_chunks using ivfflat (embedding vector_cosine_ops);
```

- **Ingesta** (server function, solo rol `admin`/`gerente`): trocea el documento, llama a Google AI Studio para obtener embeddings de cada chunk y los inserta.
- **Consulta** (`ragSearch`): embedding de la query → similitud coseno → top K chunks → se inyectan como contexto en el prompt enviado a OpenRouter.

### 6.4 Validación humana obligatoria

Un borrador solo se "consume" (`consumed_at = now()`) cuando el asesor pulsa **Enviar** tras editar. Hasta entonces, no es visible para el cliente. Esto aplica tanto a borradores generados con OpenRouter como a respuestas que hayan usado contexto RAG.

### 6.5 Manejo de errores y coste

- Capturar 401/403 (clave inválida), 429 (rate limit) y 5xx → devolver error tipado al frontend con toast claro.
- Log de uso por OR (`ai_drafts.payload.usage` con `prompt_tokens` / `completion_tokens` cuando OpenRouter los devuelva) para revisar coste.
- Timeout de 30 s en cada llamada externa.

---

## 7. Ciclo de vida de la OR (state machine)

Transiciones lineales permitidas únicamente:

```
recibido → en_diagnostico → presupuesto_enviado → aprobado → en_reparacion → listo_para_recoger → entregado
```

Excepciones controladas en código (no nuevos estados):
- **Rechazo de presupuesto:** `presupuesto_enviado → en_diagnostico` (retroceso permitido).
- **Presupuesto complementario:** se crea un nuevo `budget` sin cambiar el estado de la OR (sigue en `en_reparacion`); requiere su propia aprobación.

Cada transición:
1. Se valida en server function `transitionOR({orId, toStatus, note?})`.
2. Inserta fila en `or_status_history`.
3. Genera mensaje sugerido para el cliente (no lo envía automáticamente — el recepcionista lo confirma).

---

## 8. Métricas (panel gerente)

Dos vistas SQL materializadas o consultas directas:

```sql
-- Tiempo medio de aprobación
select avg(extract(epoch from (b.approved_at - b.sent_at)) / 3600) as avg_hours
from budgets b
where b.status = 'aprobado' and b.sent_at >= now() - interval '30 days';

-- Volumen de mensajes entrantes del cliente (proxy de "menos llamadas")
select date_trunc('week', created_at) as week, count(*)
from messages where sender = 'cliente' group by 1 order by 1;
```

El panel del gerente muestra ambas como cards + gráfico de líneas (recharts).

---

## 9. Estructura de rutas

```
src/routes/
  __root.tsx                          # shell html + providers
  index.tsx                           # landing → redirige a /login o /dashboard
  login.tsx                           # email + contraseña
  c.$token.tsx                        # PORTAL CLIENTE (público, sin auth)

  _authenticated.tsx                  # guard: requiere sesión
  _authenticated/dashboard.tsx        # lista de ORs activas
  _authenticated/or.new.tsx           # crear OR
  _authenticated/or.$id.tsx           # detalle OR (estado, presupuesto, chat, IA)

  _authenticated/_gerente.tsx         # guard: rol gerente
  _authenticated/_gerente/metricas.tsx

  api/public/magic/$token.ts          # (opcional) endpoint para validar token vía fetch
```

---

## 10. RGPD y consentimiento

- En el primer acceso al portal del cliente vía magic link: banner con texto legal y botón **"Acepto"**. Hasta que se acepte, no se muestra el contenido.
- Al aceptar: `update customers set gdpr_consent_at = now() where id = ...`.
- Datos personales mínimos: nombre, teléfono, matrícula, opcional email.
- Política de retención: 5 años desde la entrega (factura/garantía); luego anonimización (script programado, fuera del MVP automatizado pero documentado).
- Derecho de borrado: server function `eraseCustomer({customerId})` accesible solo a rol `admin`/`gerente`. Anonimiza en lugar de eliminar para mantener integridad de históricos.

---

## 11. Requisitos no funcionales — implementación

| Requisito | Cómo se cumple |
|---|---|
| Carga del portal < 3s en 4G | SSR de TanStack Start; sin imágenes pesadas; tipografía system-ui o variable autohospedada. |
| Sin instalación para el cliente | Magic link → web responsive; viewport meta correcto; PWA opcional en fase 2. |
| Validación humana de IA | `ai_drafts.consumed_at` solo se rellena al pulsar "Enviar" tras edición manual. |
| Trazabilidad | `or_status_history` + `created_by`/`sent_by` en cada tabla relevante. |
| Idioma único | Strings hardcoded en español; sin librería i18n. |

---

## 12. Decisiones explícitamente diferidas

- WhatsApp Business API oficial (fase 2).
- Multi-tenant / SaaS (fase 2).
- Pagos online (fase 3).
- App nativa (no planeada).
- Integración DMS/ERP (fase 2 según taller piloto).
- PWA / offline para el portal del cliente.

---

## 13. Próximo artefacto

`tasks.md` — descomposición en tareas implementables en orden de ejecución (setup → auth → modelo de datos → portal cliente → back-office → IA → métricas → RGPD).

> **Nada de código se escribe hasta que este `design.md` esté aprobado.**
