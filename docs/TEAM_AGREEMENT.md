# Acuerdo de colaboración del equipo

## Propósito

Somos dos desarrolladores con experiencia limitada y herramientas de IA distintas. Queremos crear aplicaciones pequeñas, aprender mientras trabajamos y adoptar prácticas semiprofesionales sin añadir burocracia innecesaria.

La IA puede facilitar la planificación y asesorar técnicamente. No sustituye las decisiones de las dos personas ni puede aprobar por sí sola cambios de alcance.

## Roles

### Los dos desarrolladores

Ambos participan en definir el problema, aprobar el alcance y los criterios de aceptación, elegir las prioridades del sprint, revisar las decisiones de arquitectura compartidas y comprobar el resultado integrado.

### Responsable de una tarea

Cada tarea tiene una sola persona responsable de llevarla a término. Puede usar su IA preferida, pero debe respetar las especificaciones compartidas, explicar los cambios y probarlos.

### Revisor

La otra persona revisa el pull request. La revisión se centra en el comportamiento, los criterios de aceptación, los posibles errores y la compatibilidad; no en imponer preferencias personales de estilo.

### IA facilitadora

La IA puede convertir ideas en preguntas y especificaciones, proponer arquitectura mínima, recomendar reparto de tareas, detectar dependencias y preparar issues y listas de comprobación.

La IA no puede inventar requisitos, dar por aprobadas propuestas, cambiar el alcance por iniciativa propia ni afirmar que ejecutó pruebas o acciones que no ejecutó.

## Cómo tomamos decisiones

### Producto y alcance

Ambos desarrolladores acuerdan el objetivo, las funcionalidades prioritarias y los criterios de aceptación. La IA propone; las personas deciden.

### Decisiones técnicas locales

La persona responsable puede decidir detalles internos que no cambien las interfaces, requisitos, dependencias ni arquitectura acordada. Si la decisión afectará al trabajo futuro, se registra.

### Decisiones técnicas compartidas

Requieren acuerdo de ambos:
- cambiar lenguaje, framework o herramientas principales;
- modificar contratos utilizados por varias partes;
- introducir una dependencia importante;
- cambiar formatos de datos persistidos;
- alterar alcance o criterios de aceptación;
- modificar archivos compartidos de los que dependa el otro trabajo.

### Si hay desacuerdo

1. Cada persona explica el problema y sus restricciones.
2. La IA presenta hasta tres opciones con costes, riesgos y consecuencias.
3. Si no es evidente la mejor opción, se construye una prueba de concepto pequeña.
4. Ambos revisan los resultados y deciden.
5. Se registra la decisión en docs/DECISIONS.md.

No se resuelve un desacuerdo dejando que una IA “gane” por sonar más convincente. Si no hay acuerdo, se pospone la decisión y se avanza en tareas independientes que no la bloqueen.

## Ritmo de trabajo

### Inicio de sprint

Reunión breve de 15–30 minutos:
1. Revisar qué funciona actualmente.
2. Elegir un objetivo demostrable.
3. Seleccionar pocas tareas pequeñas.
4. Acordar criterios de aceptación, responsables, revisores y dependencias.
5. Confirmar cómo se probará el resultado integrado.

### Durante el sprint

Cada persona actualiza la issue si se bloquea, descubre un supuesto incorrecto o necesita cambiar el alcance. Los cambios relevantes se comunican al otro antes de modificar contratos o archivos compartidos.

### Cierre de sprint

1. Integrar los pull requests aceptados.
2. Ejecutar la aplicación y las pruebas de regresión pertinentes.
3. Comparar el resultado con el objetivo del sprint.
4. Registrar lo terminado, lo pendiente y los problemas encontrados.
5. Elegir una o dos mejoras del proceso para el próximo sprint.

## Reglas de colaboración

- Una tarea tiene un responsable y, cuando sea posible, un revisor distinto.
- No trabajar simultáneamente en el mismo archivo sin coordinarse.
- Mantener las ramas pequeñas y los pull requests fáciles de revisar.
- No integrar cambios que no se hayan probado de forma razonable.
- La IA debe distinguir lo que conoce, lo que infiere y lo que no ha podido verificar.
- El objetivo es entregar una aplicación funcional y aprender, no maximizar la cantidad de código generado.
