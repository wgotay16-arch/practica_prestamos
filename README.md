# Práctica: Préstamo de equipo en Odoo 20.0

**Estudiante:** Jose Roberto Funez Cruz  
**Número de cuenta:** 1709200400244  
**Asignatura:** Programación de Negocios · UNICAH

## Objetivo
Desarrollar el módulo `prestamo_unicah` para registrar equipos, préstamos y devoluciones, siguiendo la guía práctica.

## Respuestas

### Paso 1. Catálogo de equipos
1. **¿Qué pasa al desmarcar Activo?** El equipo se archiva y deja de aparecer en las búsquedas habituales. Es preferible a borrarlo porque conserva el registro y su historial.
2. **¿Para qué sirve `copy=False` en `codigo`?** Evita duplicar automáticamente el código de inventario cuando se copia un equipo. El nuevo equipo debe recibir su propio código.

### Paso 2. Registro de préstamos
1. **`_name` y `_inherit`:** `_name` crea el modelo nuevo `prestamo.prestamo`; `_inherit = ["mail.thread"]` le añade las funciones de mensajería e historial.
2. **`tracking=True`:** registra automáticamente los cambios del campo `state` en el chatter del préstamo.

### Paso 3. Equipos del préstamo
1. **Parámetros de `One2many`:** `"prestamo.linea"` es el modelo de las filas y `"prestamo_id"` es el campo inverso que vincula cada fila con su préstamo.
2. **Al borrar el préstamo:** sus líneas se eliminan automáticamente por `ondelete="cascade"` en `prestamo_id`. Los registros de equipos siguen existiendo.

### Paso 4. Flujo de estados
1. **¿Por qué validar estado otra vez?** Porque ocultar botones solo controla la interfaz. El método debe impedir acciones no válidas aunque se invoquen desde una API o una llamada directa.
2. **`linea_ids.equipo_id.write(...)`:** reúne los equipos de todas las líneas y actualiza su estado de una vez. Odoo opera sobre conjuntos de registros, por eso no se necesita un `for` por equipo.

### Paso 5. Reglas del préstamo
1. **¿Por qué hace falta validar la disponibilidad?** El dominio de `equipo_id` solo filtra las opciones al elegir. El estado del equipo puede cambiar antes de confirmar el préstamo, así que se comprueba de nuevo al pulsar **Prestar**.
2. **¿Cuándo se ejecutan?** `@api.constrains` valida al crear o modificar los campos indicados. La validación de `action_prestar` ocurre cuando se ejecuta el botón (o se llama al método), justo antes de entregar los equipos.

### Paso 6. Contacto, kanban y búsqueda
1. **¿Qué ocurre al arrastrar una tarjeta?** El kanban cambia el valor `estado` del equipo y lo mueve a la columna correspondiente. Ese movimiento **no equivale a confirmar un préstamo**; modificar estados a mano puede generar incoherencias con los préstamos.
2. **¿`prestamo_ids` crea una columna nueva en contactos?** No. El `One2many` es una relación inversa basada en `partner_id` de `prestamo.prestamo`; las filas se almacenan en la tabla de préstamos.

## Retos opcionales incluidos
1. Botón **Marcar atrasado** con validación de fecha y mensaje en el chatter.
2. Filas atrasadas en rojo y devueltas en gris.
3. Contador de las líneas de préstamo que incluyen a cada equipo (incluye borradores).
4. Botones **Enviar a mantenimiento** y **Marcar disponible**.

## Instalación y pruebas
Consulte [`GUIA_INSTALACION_DOCKER.md`](GUIA_INSTALACION_DOCKER.md) y marque las pruebas en [`PRUEBAS_PENDIENTES.md`](PRUEBAS_PENDIENTES.md) después de ejecutarlas en Odoo.

El código se preparó según la práctica; las pruebas en un Odoo real y la creación del repositorio público están pendientes de su ejecución.
