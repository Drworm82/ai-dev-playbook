# Empieza aquí: guía paso a paso

Sigue estos pasos cada vez que vayan a iniciar una aplicación nueva usando este playbook.

## Usar GitHub Issues y Projects

No es necesario pagar para empezar. Aprende estas funciones con los recursos oficiales:

- [Curso interactivo: Introduction to GitHub](https://github.com/skills/introduction-to-github) — ramas, commits y pull requests.
- [Guía rápida de Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/quickstart) — registrar y asignar tareas.
- [Guía rápida de Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/quickstart-for-projects) — organizar tareas en un tablero.
- [Centro de aprendizaje de GitHub](https://skills.github.com/) — más ejercicios prácticos.

### Cómo aplicarlo a este playbook

Usa las Issues de este repositorio para registrar mejoras al propio sistema de trabajo. Cuando creen una aplicación a partir de esta plantilla, gestionen las tareas de esa aplicación en el repositorio nuevo, no en el playbook original.

Para cada tarea de desarrollo:

1. Crea una Issue con el objetivo, el contexto y los criterios de aceptación.
2. Asigna una persona responsable y, si es posible, una revisora.
3. Añade la Issue al GitHub Project del repositorio de la aplicación.
4. Usa estados sencillos: **Backlog**, **Ready**, **In progress**, **In review** y **Done**.
5. Vincula el pull request a la Issue; por ejemplo, escribe Closes #12 en la descripción, sustituyendo el número por el de la Issue.
6. Cierra la tarea solo cuando el cambio esté revisado, probado e integrado.

Empiecen con un tablero y pocas columnas. No creen campos personalizados ni automatizaciones hasta que tengan una necesidad concreta.

### Configuración recomendada para el repositorio de cada aplicación

Cuando creen el repositorio de su primera aplicación, empiecen con estas tres herramientas:

- **GitHub Issues — registrar cada tarea.** Cada Issue debe incluir el objetivo, el contexto, una persona responsable, criterios de aceptación y cómo probar el resultado. Usen los comentarios para preguntas y acuerdos relacionados con esa tarea.
- **GitHub Projects — visualizar el trabajo.** Creen un tablero con cinco estados: **Backlog** (ideas o tareas pendientes de priorizar), **Ready** (lista para comenzar), **In progress** (en desarrollo), **In review** (esperando revisión y pruebas) y **Done** (revisada, probada e integrada). Pueden adaptar los nombres a su forma de trabajar.
- **Pull Requests — revisar e integrar cambios.** La persona responsable sube una rama y abre un pull request hacia `main`; la otra persona revisa el cambio y las pruebas antes de integrarlo. Vinculen el pull request con su Issue, por ejemplo escribiendo `Closes #12` en la descripción.

**Flujo resumido:** Issue → Project (Ready) → rama y desarrollo → Pull Request (In review) → revisión y pruebas → integración en `main` → Done.

Usen estas herramientas en el repositorio de la aplicación que estén desarrollando. Reserven `ai-dev-playbook` para mantener y mejorar las plantillas y reglas comunes. No necesitan configurar automatizaciones ni campos adicionales al principio.

## Paso 1 — Crear el repositorio de la aplicación

1. Abre el repositorio plantilla `ai-dev-playbook`.
2. En GitHub, usa **Use this template → Create a new repository**. Si no aparece esa opción, revisa en Settings que el repositorio esté marcado como template repository; como alternativa, crea un repositorio nuevo y copia los archivos.
3. Ponle el nombre de la aplicación y elige si será público o privado.
4. Crea el repositorio nuevo y clónalo en tu computadora.
5. No programes todavía.

El repositorio nuevo será el repositorio de trabajo de la aplicación. Conserva el playbook original como plantilla para proyectos futuros.

## Paso 2 — Acordar la idea

Hablen y escriban en `docs/PROJECT_BRIEF.md`:
- qué problema quieren resolver;
- quién usará la aplicación;
- qué debería poder hacer la primera versión;
- qué no quieren construir todavía;
- restricciones conocidas y tecnologías preferidas, si las hay.

No necesitan tener todas las respuestas. Dejen como “por decidir” lo que todavía no sepan.

## Paso 3 — Pedir a la IA que prepare el proyecto

1. Abre `prompts/PROJECT_KICKOFF.md`.
2. Copia el prompt en la IA que vaya a facilitar la planificación.
3. Adjunta o proporciona el contenido de los documentos del repositorio, si la IA no puede leer GitHub directamente.
4. Pídele que siga las fases del prompt y que empiece haciendo preguntas, no generando código.
5. Los dos revisan el resumen del objetivo y responden las preguntas necesarias.

**No pasen a la arquitectura hasta que ambos estén de acuerdo con el objetivo y el alcance inicial.**

## Paso 4 — Aprobar el framework de trabajo y la arquitectura

La IA debe proponer, según la aplicación:
- lenguaje, framework y herramientas;
- estructura inicial de carpetas;
- componentes o módulos y sus responsabilidades;
- cómo se comunicarán las partes;
- cómo ejecutar y probar la aplicación;
- riesgos, alternativas y cosas que se posponen.

Aquí, “framework” significa tanto las tecnologías de la aplicación como su estructura técnica de trabajo; la IA debe distinguir ambas cosas.

Ambos revisan y aprueban la propuesta. Registren las decisiones importantes en `docs/DECISIONS.md` y actualicen `docs/PROJECT_BRIEF.md`. No adopten una arquitectura compleja solo porque la IA la proponga.

## Paso 5 — Definir funcionalidades y sprints

1. Identifiquen las funcionalidades que hacen falta para una primera versión funcional.
2. Para cada funcionalidad importante, creen una especificación usando `specs/FEATURE_TEMPLATE.md`.
3. Usen `prompts/SPRINT_PLANNING.md` para pedir a la IA que ordene las funcionalidades y proponga los sprints.
4. Revisen dependencias, tamaño de tareas, criterios de aceptación y pruebas.
5. Ambos aprueban el plan antes de empezar a programar.

El primer sprint debe entregar una parte funcional y comprobable. No intenten construir todo el producto en el primer sprint.

## Paso 6 — Asignar las tareas

Cada tarea debe tener:
- una persona responsable de implementarla;
- la otra persona como revisora, siempre que sea posible;
- una especificación o descripción clara;
- criterios de aceptación;
- instrucciones de prueba;
- dependencias conocidas.

Repartan el trabajo por funcionalidades o tareas completas, no simplemente por cantidad de archivos. Alternen responsabilidades para que ambos aprendan.

## Paso 7 — Crear una rama por tarea

Para cada tarea, creen una rama desde la versión actualizada de `main`, por ejemplo:
- `feat/12-add-task-list`
- `fix/18-handle-empty-input`
- `docs/21-update-setup`

**Regla recomendada:** una rama por tarea o funcionalidad independiente, no una rama compartida por todo el sprint. Un sprint puede tener varias ramas y varios pull requests. Así pueden revisar e integrar cada cambio por separado.

Antes de editar, cada persona y su IA deben leer `AGENTS.md`, la descripción de la tarea, la especificación pertinente y los archivos relacionados. Si falta información importante, deben preguntar en lugar de inventarla.

## Paso 8 — Implementar y probar

La persona responsable:
1. confirma qué comportamiento va a implementar;
2. identifica los archivos que necesita modificar;
3. hace cambios limitados a la tarea;
4. ejecuta la aplicación y las pruebas que pueda ejecutar;
5. registra claramente las pruebas que no pudo realizar;
6. actualiza la documentación si cambió el comportamiento acordado.

No acepten una afirmación de la IA como prueba de que algo funciona: ejecútenlo ustedes.

## Paso 9 — Abrir un pull request y revisar

1. Suban la rama a GitHub.
2. Abran un pull request hacia `main`.
3. Describan el cambio, enlacen la issue y expliquen cómo probarlo.
4. La otra persona revisa los cambios y ejecuta las pruebas relevantes.
5. Si hay observaciones, el autor las corrige y vuelve a pedir revisión.

No fusionen solo porque el código “parece correcto”. Debe cumplir los criterios acordados y no romper lo que ya funcionaba.

## Paso 10 — Integrar en main

Solo después de la revisión y de las pruebas acordadas, integren el pull request en `main`. Si ambos deben aprobar explícitamente, no lo hagan hasta que los dos estén de acuerdo.

Después de integrar:
- actualicen la copia local de `main`;
- ejecuten la aplicación integrada;
- comprueben las funciones relacionadas;
- resuelvan cualquier regresión antes de continuar con trabajo dependiente.

`main` debe ser la versión compartida que se considera estable, no el lugar donde se prueba código incompleto.

## Paso 11 — Cerrar el sprint

Al final del sprint, ambos:
1. demuestran la funcionalidad integrada;
2. revisan qué criterios se cumplieron;
3. anotan tareas incompletas y por qué;
4. registran decisiones que deban conservarse;
5. eligen el siguiente objetivo.

No declaren un sprint terminado solo porque se cerraron las issues; debe existir un resultado integrado que puedan ejecutar o demostrar.

## Si algo sale mal

- Si la IA inventa comportamiento, detengan el cambio y vuelvan a la especificación.
- Si dos tareas necesitan el mismo archivo, coordinen el orden o definan primero una interfaz.
- Si no saben qué decisión técnica tomar, pidan alternativas con ventajas y desventajas y hagan una prueba pequeña si hace falta.
- Si una prueba falla, no oculten el fallo ni integren como si hubiera pasado.
- Si la planificación resulta demasiado pesada, simplifiquen el proceso sin eliminar los acuerdos, la revisión ni la verificación.
