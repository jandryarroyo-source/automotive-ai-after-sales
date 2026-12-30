# Tasks — Atención al cliente para taller mecánico (MVP)

> Descomposición ejecutable de `requirements.md` + `design.md`.
> Orden estricto: cada bloque depende del anterior. No saltar fases.
> Convención: `[ ]` pendiente · `[x]` hecho · `(R)` requiere revisión humana antes de cerrar.

---

## Fase 0 — Preparación

- [ ] 0.1 Activar **Lovable Cloud** (Postgres + Auth + Storage).
- [ ] 0.2 Registrar secrets de proyecto:
  - `OPENROUTER_API_KEY`
  - `OPENROUTER_MODEL` (ej. `openai/gpt-4o-mini`)
  - `GOOGLE_AI_STUDIO_API_KEY`
- [ ] 0.3 Confirmar stack base (TanStack Start v1 + React 19 + Tailwind v4 + shadcn/ui) y limpiar `src/routes/index.tsx` placeholder.

---

## Fase 1 — Modelo de datos (migraciones SQL)

- [ ] 1.1 Crear extensión `pgvector`.
- [ ] 1.2 Crear enums: `app_role`, `or_status`, `budget_status`, `message_sender`.
- [ ] 1.3 Tabla `profiles` (FK a `auth.users`) + trigger `on_auth_user_created`.
- [ ] 1.4 Tabla `user_roles` + función `has_role()` SECURITY DEFINER.
- [ ] 1.5 Tablas de negocio: `customers`, `vehicles`, `repair_orders`, `or_status_history`.
- [ ] 1.6 Tablas de presupuesto: `budgets`, `budget_lines`.
- [ ] 1.7 Tablas de comunicación: `messages`, `magic_links`, `ai_drafts`, `surveys`.
- [ ] 1.8 Tablas RAG: `documents`, `document_chunks` (vector(768) + índice ivfflat).
- [ ] 1.9 Activar RLS y políticas según matriz del `design.md` §3.4.
- [ ] 1.10 (R) Revisar políticas con `security--run_security_scan`.

---

## Fase 2 — Autenticación interna del taller

- [ ] 2.1 Configurar Lovable Cloud Auth (email + password, sin confirmación email para MVP).
- [ ] 2.2 Ruta `src/routes/login.tsx` (formulario shadcn).
- [ ] 2.3 Layout `src/routes/_authenticated.tsx` con guard de sesión en `beforeLoad`.
- [ ] 2.4 Layout `src/routes/_authenticated/_gerente.tsx` con guard de rol vía `has_role`.
- [ ] 2.5 Hook `useCurrentUserRole()` que consulta `user_roles`.
- [ ] 2.6 Pantalla de logout y manejo de sesión expirada.

---

## Fase 3 — Back-office: gestión de OR

- [ ] 3.1 `src/routes/_authenticated/dashboard.tsx`: lista de ORs activas con filtros por estado.
- [ ] 3.2 `src/routes/_authenticated/or.new.tsx`: alta de cliente + vehículo + OR (formulario único).
- [ ] 3.3 `src/routes/_authenticated/or.$id.tsx`: detalle de OR (tabs: estado, presupuesto, chat).
- [ ] 3.4 Server function `transitionOR({orId, toStatus, note?})` con validación de máquina de estados.
- [ ] 3.5 Componente `<StatusTimeline>` que lee `or_status_history`.
- [ ] 3.6 Server function `createMagicLink({orId})` (token 32 bytes, expiración 90 días).

---

## Fase 4 — Portal del cliente (magic link)

- [ ] 4.1 Ruta pública `src/routes/c.$token.tsx` con loader que llama `getClientPortalData({token})`.
- [ ] 4.2 Server function `getClientPortalData` (sin auth Supabase, valida token en `magic_links`).
- [ ] 4.3 Banner RGPD bloqueante en primera visita → server function `acceptGdpr({token})`.
- [ ] 4.4 Vista de estado del vehículo (timeline simplificado) + datos de la OR.
- [ ] 4.5 Vista de presupuesto con botones **Aprobar** / **Rechazar** → server functions `approveBudget` / `rejectBudget` (verifican token).
- [ ] 4.6 Chat con el taller: server function `postClientMessage({token, body})`.
- [ ] 4.7 Encuesta post-entrega visible solo si `status='entregado'` y no existe `survey`.
- [ ] 4.8 QA mobile a 360px de ancho, tiempo de carga < 3s.

---

## Fase 5 — Mensajería WhatsApp asistida

- [ ] 5.1 Botón "Enviar enlace por WhatsApp" en `or.$id.tsx`.
- [ ] 5.2 Helper `buildWhatsappUrl({phone, text})` que devuelve `https://wa.me/<phone>?text=<encoded>`.
- [ ] 5.3 Plantillas de texto por evento (alta, presupuesto enviado, listo para recoger).
- [ ] 5.4 Server function `logTallerMessage({orId, body})` que registra en `messages` al hacer clic.

---

## Fase 6 — IA: borradores con OpenRouter + RAG

- [ ] 6.1 `src/server/ai.server.ts`: cliente OpenRouter (fetch + headers + timeout 30s).
- [ ] 6.2 `src/server/embeddings.server.ts`: cliente Google AI Studio (text-embedding-004).
- [ ] 6.3 Server function `ragSearch({query, topK})` con búsqueda coseno en `document_chunks`.
- [ ] 6.4 Server function `generateAIDraft({orId, kind, context})`:
  - Carga OR + historial.
  - Llama `ragSearch` si `kind='budget'`.
  - Llama OpenRouter con prompt específico (JSON para budget, texto plano para reply).
  - Inserta en `ai_drafts` con `consumed_at=null`.
- [ ] 6.5 UI en `or.$id.tsx`: botón **Generar borrador con IA** (presupuesto y respuesta) → editor pre-rellenado.
- [ ] 6.6 Server function `sendAIReply({draftId, finalBody})` que inserta en `messages` y marca `consumed_at`.
- [ ] 6.7 Server function `confirmAIBudget({draftId, lines})` que crea `budget` + `budget_lines` y marca `consumed_at`.
- [ ] 6.8 Manejo de errores 401/429/5xx con toast claro.

---

## Fase 7 — Ingesta de documentos para RAG

- [ ] 7.1 `src/routes/_authenticated/_gerente/documentos.tsx`: subida de PDF/TXT (solo admin/gerente).
- [ ] 7.2 Server function `ingestDocument({title, content})`: trocea en chunks de ~800 tokens, embeddings vía Google AI Studio, insert en batch.
- [ ] 7.3 Lista de documentos cargados con opción de eliminar.

---

## Fase 8 — Métricas (panel gerente)

- [ ] 8.1 `src/routes/_authenticated/_gerente/metricas.tsx`.
- [ ] 8.2 Server function `getMetrics({fromDate, toDate})`:
  - Tiempo medio de aprobación de presupuestos.
  - Volumen semanal de mensajes entrantes del cliente.
  - Distribución de ORs por estado.
- [ ] 8.3 Cards + gráfico de líneas con `recharts`.

---

## Fase 9 — RGPD y borrado

- [ ] 9.1 Texto legal y banner reutilizable en portal cliente (Fase 4.3 ya cubre el flujo).
- [ ] 9.2 Server function `eraseCustomer({customerId})` (solo admin/gerente): anonimiza nombre/teléfono/email, conserva históricos.
- [ ] 9.3 UI de búsqueda de cliente y botón "Borrar (RGPD)" con confirmación.
- [ ] 9.4 Documentar política de retención (5 años) en README.

---

## Fase 10 — QA, seguridad y publicación

- [ ] 10.1 `security--run_security_scan` y resolver findings críticos.
- [ ] 10.2 Pruebas manuales del recorrido completo (alta OR → magic link → presupuesto IA → aprobación cliente → entrega → encuesta).
- [ ] 10.3 Verificar SEO básico en portal cliente (title, description, viewport).
- [ ] 10.4 Verificar que ningún secret aparece en el bundle del navegador.
- [ ] 10.5 (R) Revisión final con el usuario antes de publicar.

---

## Dependencias de orden (resumen)

```
0 → 1 → 2 → 3 → 4 → 5
              ↘ 6 ← 7
              ↘ 8
              ↘ 9
              ↘ 10
```

Fases 5-9 pueden paralelizarse una vez completadas 1-4. Fase 10 cierra siempre al final.
