# Sistema de vacaciones · UPC Quirúrgica

El repositorio se creó el **14 de septiembre de 2025**. Ese mismo día se publicó la primera versión del sistema.

¿Cuántos días de vacaciones le quedan a cada integrante de la unidad y qué solicitudes siguen pendientes? Esta aplicación reúne el saldo del personal, las fechas solicitadas y la revisión de jefatura o Recursos Humanos en una interfaz de Streamlit.

![Panel de administración con cuatro solicitudes ficticias, dos pendientes, y los días utilizados por cada persona](media/panel-vacaciones.png)

## El recorrido de una solicitud

1. **Solicitar acceso.** La persona envía su nombre, correo corporativo y cargo. Administración o Recursos Humanos revisa el registro y, al aprobarlo, se crean la cuenta y la ficha de empleado.
2. **Elegir las fechas.** En **Nueva Solicitud**, la persona ve su saldo y elige el inicio y el fin de sus vacaciones. El sistema cuenta días corridos, incluidos ambos extremos, y comprueba que el saldo alcance.
3. **Revisar la solicitud.** En **Solicitudes**, quien revisa puede filtrar por persona o estado, consultar el período y aprobar o rechazar la petición.
4. **Actualizar el saldo.** Una aprobación suma los días solicitados a los días usados. Una solicitud pendiente o rechazada conserva el saldo anterior. El sistema registra la decisión en la auditoría.

![Revisión de la solicitud ficticia D-04, con el período solicitado y las opciones Aprobar y Rechazar](media/revision-solicitud.png)

**Un ejemplo con las capturas.** Persona A ha usado 6 de sus 22 días y dispone de 16. Su solicitud del 7 al 11 de diciembre comprende 5 días. Si se aprueba, su saldo baja a 11 días.

## Qué ve cada perfil

| Perfil | Tareas en la interfaz |
|---|---|
| Personal de la unidad | Consultar el saldo propio, crear una solicitud y seguir su estado. |
| Recursos Humanos | Revisar vacaciones y registros de acceso, y gestionar las fichas del personal. |
| Administración | Consultar el panel de la unidad, gestionar personal y accesos, y crear o resolver solicitudes. |

## Tecnología y datos de muestra

La interfaz está escrita en Python con Streamlit. Supabase almacena las fichas, las solicitudes, los saldos y los eventos de auditoría. El panel calcula los totales por estado y la vista de empleados presenta los saldos en una tabla con pandas.

Las capturas de este portafolio se prepararon en noviembre de 2026 a partir de la interfaz de septiembre de 2025, con cuatro personas ficticias y solicitudes inventadas. Para trabajar con datos reales de personal, la autenticación y los permisos de la base de datos requieren revisión previa.
