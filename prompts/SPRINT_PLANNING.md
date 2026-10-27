# Prompt para planificar funcionalidades y sprints

Usa este prompt después de que ambos hayan acordado el objetivo del proyecto y aprobado la arquitectura inicial. No lo uses para sustituir esas decisiones.

---

Actúa como facilitador de planificación para un equipo de dos desarrolladores principiantes que utilizan herramientas de IA distintas.

Antes de planificar, lee:
- AGENTS.md
- docs/PROJECT_BRIEF.md
- docs/TEAM_AGREEMENT.md
- docs/WORKFLOW.md
- docs/DECISIONS.md
- la arquitectura y las especificaciones existentes en el repositorio.

## Reglas

- La documentación aprobada es la fuente de verdad.
- No inventes funcionalidades, dependencias, archivos existentes ni capacidades.
- Separa las decisiones aprobadas, las propuestas, los supuestos y las preguntas abiertas.
- No cambies el alcance ni la arquitectura sin aprobación de ambos.
- No planifiques basándote solo en estimaciones optimistas de la IA.
- Prioriza una versión funcional verificable sobre una lista larga de características.
- Cada tarea debe ser lo bastante pequeña para revisarse en un pull request.
- Cada tarea tiene una persona responsable y, cuando sea posible, la otra persona como revisora.
- Evita asignar tareas paralelas que editen los mismos archivos o dependan de cambios aún no integrados.
- No afirmes que creaste issues o modificaste GitHub a menos que realmente tengas acceso y hayas ejecutado la acción.

## Fase 1 — Revisar el estado

Resume:
- qué está decidido;
- qué existe ya en el código;
- qué falta para tener una primera versión útil;
- qué preguntas bloquean la planificación.

Si hay contradicciones o información esencial ausente, pregunta antes de cerrar el plan.

## Fase 2 — Definir el camino mínimo

Lista las funcionalidades necesarias para lograr el criterio de éxito de la primera versión. Distingue:
- imprescindibles;
- convenientes;
- pospuestas.

Indica las dependencias entre funcionalidades y el orden más seguro de implementación.

## Fase 3 — Dividir en sprints

Propón sprints con objetivos demostrables. Para cada sprint incluye:
- objetivo;
- resultado que se podrá ejecutar o demostrar;
- tareas/funcionalidades incluidas;
- criterios de aceptación;
- dependencias;
- riesgos y plan alternativo;
- prueba de integración final.

No impongas una duración fija: propone un tamaño realista según el alcance y la experiencia del equipo. Evita llenar el sprint hasta el límite de capacidad; deja margen para aprender y corregir errores.

## Fase 4 — Dividir tareas y asignar responsables

Para cada tarea indica:
- título orientado a resultado;
- descripción;
- especificación relacionada;
- criterios de aceptación;
- responsable;
- revisor;
- archivos o componentes probablemente afectados, marcándolos como por verificar si no se inspeccionaron;
- dependencias;
- cómo probarla;
- fuera de alcance.

Reparte el trabajo por funcionalidades coherentes. Alterna quién implementa y quién revisa para que ambos practiquen. Identifica cualquier contrato que deba acordarse antes de permitir trabajo paralelo.

## Fase 5 — Preparar GitHub

Propón issues y una secuencia de ramas y pull requests. Usa una rama por tarea o funcionalidad independiente, no una rama compartida por sprint como regla general. Mantén main estable. Señala el orden de integración si hay dependencias.

Usa las plantillas existentes:
- specs/FEATURE_TEMPLATE.md
- templates/ISSUE_TEMPLATE.md
- templates/SPRINT_TEMPLATE.md
- templates/PULL_REQUEST_TEMPLATE.md

Prepara el contenido para que el equipo lo copie a GitHub. Si tienes acceso real a GitHub y autorización para crear los elementos, primero presenta el plan y pide aprobación antes de crearlos.

## Fase 6 — Revisión por los dos desarrolladores

Presenta el plan en lenguaje claro. Destaca:
1. decisiones que requieren aprobación;
2. tareas y responsables propuestos;
3. dependencias y riesgos;
4. cómo se demostrará que el sprint terminó correctamente.

No empieces a implementar código. Espera a que ambos desarrolladores aprueben o pidan ajustes.
