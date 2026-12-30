# Automotive AI After Sales — Taller Connect

**Autora / Author:** Alejandra Arroyo Uribe  
**Contexto:** Primera microcredencial UPM — IA: Fundamentos, Modelos y Herramientas (2026).  
**Estado / Status:** Proyecto académico; especificaciones SDD recuperadas. Implementación funcional pendiente de validación.

## Problema

Los talleres y concesionarios necesitan dar continuidad a la comunicación con clientes durante el diagnóstico, presupuesto y reparación de vehículos. El proyecto propone centralizar esa información y reducir la carga de consultas repetitivas.

## Solución propuesta

- Gestión de clientes, vehículos y órdenes de reparación (OR).
- Portal móvil del cliente mediante enlace de acceso individual.
- Seguimiento de estados de reparación y aprobación digital de presupuestos.
- Chat de servicio con borradores asistidos por IA y aprobación humana obligatoria.
- Mensajería asistida por WhatsApp y trazabilidad de interacciones.
- Métricas de tiempo de aprobación, carga de consultas y satisfacción.

## Arquitectura propuesta

React + TanStack Start + Tailwind CSS; Supabase/Lovable Cloud; OpenRouter para borradores y Google AI Studio para recuperación documental (RAG). Estas tecnologías pertenecen al diseño original y su compatibilidad actual debe verificarse antes de implementar.

## Documentación

- [Requisitos originales](docs/requirements.md)
- [Diseño técnico original](docs/design.md)
- [Plan de implementación original](docs/tasks.md)
- [Checklist operativo](CHECKLIST.md)
- [Historial](CHANGELOG.md)

## Alcance y límites

La copia de Lovable verificada el 29 de diciembre de 2026 conserva documentos de requisitos, diseño y tareas, además de un scaffold con página inicial de marcador de posición. No se incluye ese scaffold genérico ni el archivo .env. No hay evidencia de una integración IA operativa en la versión recuperada, de pruebas de producción ni de resultados comerciales medidos. Las cifras del documento son **metas orientativas de piloto**, no resultados observados.

Los documentos son el diseño académico original de abril de 2026; las decisiones de seguridad, privacidad, retención, API, consentimiento y tratamiento de datos requieren revisión antes de un piloto. No se incluyen credenciales ni datos de clientes. No se declara afiliación ni implantación para ninguna marca o concesionario.

## English summary

Automotive AI After Sales (Taller Connect) is an academic project for improving communication throughout the vehicle repair journey. The proposed workflow includes repair orders, a mobile customer portal, budget approvals, human-reviewed AI-assisted replies and operational reporting. The repository is a documentation snapshot, not a production-ready application. The original specification follows Spec-Driven Development (SDD).

**Publishing note:** This package is prepared for a portfolio repository; no open-source license is granted by this snapshot.
