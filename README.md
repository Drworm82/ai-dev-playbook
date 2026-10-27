# AI Dev Playbook

Sistema de colaboración y desarrollo asistido por IA para equipos que trabajan con especificaciones, sprints y GitHub.

## Objetivo

Ayudar a equipos de desarrollo que utilizan herramientas de IA diferentes a colaborar de forma estructurada, mantener requisitos verificables y evitar cambios incompatibles a medida que evolucionan sus proyectos.

Este repositorio es una plantilla de trabajo, no una aplicación. Para iniciar un proyecto nuevo, úsalo como base y adapta la documentación, las especificaciones y los procesos a las necesidades y la complejidad del proyecto.

## Cómo empezar un proyecto

**Si es tu primera vez, sigue [`docs/START_HERE.md`](docs/START_HERE.md) paso a paso.** Usa [`prompts/PROJECT_KICKOFF.md`](prompts/PROJECT_KICKOFF.md) para definir el proyecto y [`prompts/SPRINT_PLANNING.md`](prompts/SPRINT_PLANNING.md) para organizar funcionalidades, tareas y sprints.


1. Completar `docs/PROJECT_BRIEF.md` y usar `prompts/PROJECT_KICKOFF.md` con la IA facilitadora. Revisar y aprobar las propuestas entre ambos antes de implementarlas.
2. Acordar el lenguaje, las herramientas y cómo ejecutar la aplicación.
3. Crear o actualizar las especificaciones de la primera funcionalidad en `specs/`.
4. Crear tareas pequeñas en GitHub Issues y asignar una persona responsable a cada una.
5. Trabajar en ramas independientes y abrir pull requests.
6. Probar la aplicación integrada antes de cerrar el sprint.

## Aprender y usar Issues / Projects

- [Curso interactivo de GitHub](https://github.com/skills/introduction-to-github)
- [Guía oficial de Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/quickstart)
- [Guía oficial de Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/quickstart-for-projects)

La guía docs/START_HERE.md explica cómo aplicar estas herramientas: Issues para describir y discutir tareas; Projects para visualizar su estado. Usen el repositorio de cada aplicación para gestionar su desarrollo y reserven este playbook para mejorar las plantillas y el método de trabajo.

## Orden de lectura para una IA

Antes de modificar código, la IA debe leer, en este orden:

1. `AGENTS.md`
2. `docs/PROJECT_BRIEF.md`
3. `docs/WORKFLOW.md`
4. La especificación de la funcionalidad correspondiente en `specs/`
5. Los archivos existentes relacionados con la tarea

Si falta información necesaria, debe preguntar o señalar explícitamente el supuesto. No debe inventar comportamiento ni arquitectura.

## Documentos

- `AGENTS.md`: reglas para las IA.
- `docs/PROJECT_BRIEF.md`: descripción y alcance del proyecto concreto.
- `docs/WORKFLOW.md`: ramas, tareas, revisiones e integración.
- `docs/START_HERE.md`: guía paso a paso desde crear el repositorio hasta cerrar el sprint.
- `prompts/SPRINT_PLANNING.md`: prompt para convertir funcionalidades acordadas en tareas y sprints.
- `docs/TEAM_AGREEMENT.md`: roles, decisiones, desacuerdos y ritmo de colaboración.
- `prompts/PROJECT_KICKOFF.md`: prompt para que una IA facilite el inicio de cada proyecto.
- `docs/DEFINITION_OF_DONE.md`: cuándo una tarea se considera terminada.
- `docs/DECISIONS.md`: registro breve de decisiones relevantes.
- `specs/FEATURE_TEMPLATE.md`: plantilla para describir funcionalidades.
- `templates/ISSUE_TEMPLATE.md`: plantilla de tarea.
- `templates/SPRINT_TEMPLATE.md`: plantilla de sprint.
- `templates/PULL_REQUEST_TEMPLATE.md`: plantilla de pull request.

## Principio de trabajo

La documentación debe ayudar a programar, no convertirse en burocracia. Documenta lo necesario para evitar ambigüedades y actualiza los archivos cuando cambie el comportamiento acordado.
