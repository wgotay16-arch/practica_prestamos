# Comprobaciones para hacer en Odoo 20 (no ejecutadas)

## Paso 1
- [ ] Aparece la aplicación **Préstamos**.
- [ ] Existen 4 equipos (dos laptops, proyector y bocina) en estado **Disponible**.
- [ ] Se crea **Micrófono 01**, código `AUD-002`.

## Paso 2
- [ ] Se crea un préstamo **Clase de Redes** con un solicitante y fecha.
- [ ] El préstamo muestra **Borrador** y chatter.

## Paso 3
- [ ] Se asignan dos equipos disponibles al préstamo.
- [ ] La cantidad muestra 2 y los días se calculan según las fechas.

## Paso 4
- [ ] Al pulsar **Prestar**, los equipos cambian a **Prestado** y los campos quedan bloqueados.
- [ ] Al pulsar **Devolver**, el préstamo cambia a **Devuelto** y los equipos a **Disponible**.

## Paso 5 — validaciones
- [ ] Error si devolución es anterior a la fecha de préstamo.
- [ ] Error por plazo de 10 días para un estudiante.
- [ ] Error al repetir equipo en un préstamo.
- [ ] Error al intentar prestar 3 equipos a un estudiante.
- [ ] Error si un equipo pasa a mantenimiento antes de pulsar **Prestar**.
- [ ] Éxito: un docente puede prestar 3 equipos durante 10 días.

## Paso 6
- [ ] Kanban de equipos agrupado por estado.
- [ ] Pestaña **Préstamos** en contacto, con historial del solicitante.
- [ ] Filtros **Activos** y **Atrasados**; agrupaciones por estado y solicitante.

## Retos
- [ ] Botón **Marcar atrasado** funciona únicamente después de la fecha límite.
- [ ] Lista marca atrasados en rojo y devueltos en gris.
- [ ] **Veces prestado** aparece en el equipo y kanban.
- [ ] Botones de mantenimiento respetan las restricciones.

Tome capturas de las comprobaciones realizadas y agréguelas al repositorio si el docente lo solicita.
