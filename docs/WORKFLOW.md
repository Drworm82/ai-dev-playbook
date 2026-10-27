# Flujo de trabajo

## 1. Planificación

- Mantener una lista corta de funcionalidades y errores pendientes en GitHub Issues.
- Cada tarea debe describir un resultado observable, no solo “programar X”.
- Una tarea debe ser lo bastante pequeña para revisarla en un pull request.
- Asignar una persona responsable. La otra persona revisará el cambio.
- Si una tarea depende de una decisión o de otra tarea, indicarlo antes de empezar.

## 2. Ramas

Usa una rama por tarea o funcionalidad independiente, no una única rama por sprint. Un sprint puede incluir varias ramas y pull requests. Cada rama debe partir de `main` actualizado y volver a integrarse mediante pull request.



Usar `main` como rama estable y ramas breves por tarea:

- `feat/12-task-list`
- `fix/18-empty-input`
- `docs/7-update-readme`

Los números son ejemplos; usar el número real de la issue cuando exista.

## 3. Trabajo individual

Antes de editar:

1. Sincronizar la rama de trabajo con `main`.
2. Leer la especificación y los archivos relevantes.
3. Acordar el alcance y los archivos principales que se modificarán.
4. Si la tarea exige cambiar un archivo compartido que la otra persona también está editando, coordinarse primero.

Durante el trabajo:

- Mantener un solo objetivo por rama.
- Hacer commits pequeños con mensajes descriptivos.
- No incluir cambios no relacionados.
- No sobrescribir trabajo ajeno para resolver un conflicto sin revisar ambas versiones.

## 4. Pull request

El autor abre un pull request hacia `main` e incluye:

- Issue relacionada.
- Resumen del cambio.
- Cómo probarlo.
- Resultado de las pruebas.
- Capturas o ejemplo de uso cuando aporten valor.
- Documentación actualizada si cambió el comportamiento.

La otra persona revisa el diff, prueba el cambio y deja comentarios concretos. El autor resuelve los comentarios antes de integrar.

## 5. Integración

- No integrar si la aplicación no arranca o una prueba esencial falla.
- Después de integrar, comprobar que `main` sigue funcionando.
- Si una funcionalidad depende de otra rama, acordar el orden de integración; no asumir que el código separado ya existe en `main`.
- Resolver conflictos conversando, comparando los cambios y probando el resultado.

## 6. Sprint ligero

Un sprint puede durar varios días o una semana; el plazo se adapta al tamaño del proyecto.

Al empezar:
- Elegir un objetivo demostrable.
- Seleccionar pocas tareas.
- Confirmar responsable, especificación y pruebas de aceptación.

Al terminar:
- Integrar y probar la aplicación completa.
- Marcar qué se completó y qué no.
- Registrar bloqueos y una mejora concreta para el siguiente sprint.

No se considera terminada una tarea solo porque la IA haya generado código.
