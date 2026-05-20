# Manual de Usuario — SizeSoft

**Versión:** Sprint 3 — Producto Final
**Dirigido a:** Product Owner, jefes de planta, supervisores de mantenimiento, operarios, auditores y administradores del sistema.

---

## 1. Introducción

SizeSoft es un ERP orientado a la gestión del mantenimiento industrial. Este manual describe paso a paso el uso del Módulo de Mantenimiento, que comprende la administración de los catálogos base (máquinas, partes, repuestos, operarios, actividades, causas y tipos de mantenimiento) y la operación diaria a través de programaciones, órdenes de servicio, transacciones de mantenimiento y bitácora de planta. El objetivo del manual es servir como referencia única para el cliente final, de modo que cualquier usuario, sin conocimiento técnico previo, pueda iniciar sesión, configurar la información base y operar el ciclo completo de mantenimiento.

### 1.1 Perfiles de usuario

- **Administrador:** configura los maestros (máquinas, partes, repuestos, operarios, actividades, causas, tipos). Es el primer rol que debe usar el sistema.
- **Supervisor / Jefe de planta:** define las programaciones de mantenimiento, crea y supervisa las órdenes de servicio, asigna actividades y causas a cada mantenimiento.
- **Operario / Técnico:** consulta las órdenes asignadas, ejecuta las actividades y registra novedades.
- **Auditor:** consulta la Bitácora de Planta para verificar la trazabilidad de las acciones realizadas en el sistema.

### 1.2 Requisitos técnicos

- Navegador moderno: Google Chrome, Microsoft Edge o Mozilla Firefox en versiones recientes.
- Conexión a internet estable.
- Resolución de pantalla recomendada: 1366 × 768 o superior.
- Cookies habilitadas, dado que la sesión se mantiene mediante una cookie firmada por compañía y usuario.

---

## 2. Acceso al sistema

### 2.1 Ingreso (Login)

1. Abra el navegador y acceda a la URL del despliegue en la nube. El enlace está publicado en el `README.md` del repositorio y en la Wiki del proyecto.
2. El sistema lo lleva automáticamente a la pantalla de Login.
3. Diligencie los campos:
   - **Compañía:** código de hasta cuatro caracteres asignado a su organización. El sistema lo convierte automáticamente a mayúsculas.
   - **Usuario:** código de usuario asignado por el administrador. También se acepta el ingreso por código QR; en ese caso el campo se prellena con el prefijo `QRCode=`.
   - **Clave:** contraseña personal de hasta veinte caracteres.
   - **Código de seguridad:** solo aparece cuando el usuario tiene sesiones activas o cuando ha habido varios intentos fallidos.
4. Pulse el botón **Ingresar** o presione **Enter** sobre el campo Clave.

Si los datos son incorrectos, el sistema muestra el mensaje "Validando sus datos de ingreso, espere por favor..." y a continuación el detalle del error. Tras varios intentos fallidos se solicita un código de seguridad y se inicia un contador regresivo de tres minutos antes de permitir reintentos.

Después de un ingreso exitoso, el sistema valida la vigencia del certificado digital y de la licencia. Si la licencia está vencida, la aplicación cierra la sesión automáticamente y muestra el mensaje correspondiente; en ese caso debe contactar al administrador. Si todo es correcto, el usuario es redirigido al Módulo de Mantenimiento y se muestra por defecto la pantalla Maestros, Máquinas, Equipos y Localidades.

### 2.2 Cerrar sesión

En la barra superior, junto al nombre de usuario, pulse el botón **Salir**. La sesión se cierra y el sistema regresa a la pantalla de Login.

---

## 3. Estructura general de la aplicación

La pantalla principal se divide en tres zonas:

- **Barra superior (Navbar):** ubicada en la parte alta, contiene el logo, el título "SizeSoft ERP", los menús desplegables **Maestros** y **Transacciones**, el nombre del usuario actual y el botón **Salir**.
- **Área de trabajo (centro):** ocupa la mayor parte de la pantalla y muestra el formulario o listado correspondiente a la opción seleccionada en el menú.
- **Panel lateral derecho:** muestra por defecto el historial de mensajes del sistema (notificaciones de guardado, errores, validaciones). Incluye un botón con el signo de interrogación que abre el Asistente IA (chatbot SizeSoft).

El menú **Maestros** contiene las opciones: Máquinas, Equipos y Localidades; Repuestos; Causas de Mantenimiento; Actividades de Mantenimiento; Mantenimientos; Operarios; y Tipos de Mantenimiento. El menú **Transacciones** contiene: Programación Mantenimientos; Órdenes de Servicio; Mantenimientos (transacción); y Bitácora de Planta.

---

## 4. Módulo MAESTROS

Los maestros son los catálogos base de información sobre los que se apoya toda la operación. Antes de empezar a usar las transacciones, el administrador debe completarlos en este orden recomendado: primero Máquinas y Partes, luego Repuestos, después Operarios, después Actividades y Causas, y finalmente las plantillas de Mantenimiento.

### 4.1 Máquinas, Equipos y Localidades (Partes de Máquina)

**Ruta:** Maestros → Máquinas, Equipos y Localidades → Listado de partes

Permite registrar las partes que componen cada máquina, por ejemplo filtros, motores o sensores. Los campos son: Código Parte (por ejemplo `A001`), Código Máquina (por ejemplo `M001`), Tipo Parte (valor numérico) y Nombre Parte (por ejemplo `Filtro de aceite`).

Acciones disponibles: el botón con la lupa abre un modal con el listado de partes existentes para consultarlas o seleccionarlas; el botón **Guardar** crea o actualiza la parte; el botón **Eliminar** borra la parte seleccionada.

Para crear una parte, diligencie los cuatro campos, pulse **Guardar** y verifique el mensaje de confirmación en el panel lateral derecho.

### 4.2 Repuestos

**Ruta:** Maestros → Repuestos

Administra el inventario base de repuestos y los asocia con las partes registradas. Los campos obligatorios son: ID Repuesto (numérico, por ejemplo `9101`), Código Parte (por ejemplo `PM100-ROD-01`) y Cantidad (entero mínimo 1). El campo Nombre Parte es de solo lectura y se carga automáticamente al consultar.

Acciones: el botón **Buscar repuesto**, ubicado en el encabezado, abre el modal con todos los repuestos existentes; el botón **Buscar parte**, junto al campo Código Parte, despliega un selector inline con búsqueda por código o nombre; el botón **Limpiar** vacía el formulario; el botón **Crear Repuesto** es visible cuando se registra uno nuevo; los botones **Guardar Cambios** y **Eliminar** son visibles al editar un repuesto existente, momento en el cual se muestra la etiqueta "Editando #ID".

Flujo recomendado: pulse **Buscar repuesto** si va a editar uno existente, o diligencie los campos si se trata de uno nuevo; use **Buscar parte** para asociarlo a una parte ya registrada; pulse **Crear Repuesto** o **Guardar Cambios**.

### 4.3 Causas de Mantenimiento

**Ruta:** Maestros → Causas de Mantenimiento

Registra los motivos por los cuales se realiza un mantenimiento. Los campos obligatorios son: Código (por ejemplo `CM-001`), Nombre (por ejemplo `Desgaste por uso`) y Tipo, que puede ser `Mantenimiento` o `Falla`.

La pantalla incluye una caja de búsqueda en la parte superior para filtrar las causas existentes por nombre o código, un formulario para registrar o editar una causa, y un sistema de notificaciones en la parte alta de la pantalla que muestra mensajes de éxito o de error y que se puede cerrar con la X.

### 4.4 Actividades de Mantenimiento

**Ruta:** Maestros → Actividades de Mantenimiento

Catálogo de tareas concretas (por ejemplo lubricar, calibrar, cambio de filtro) que más adelante se asignan a un mantenimiento desde la transacción correspondiente. Los campos son: ID actividad (numérico, por ejemplo `1`), Código actividad (por ejemplo `LUBRICARR`), Nombre actividad (por ejemplo `Lubricar componentes`), Descripción (por ejemplo `Aplicar lubricante en piezas móviles`), Tipo Mantenimiento (`Preventivo`, `Correctivo` o `Reactivo`) y Activo (`Activo` o `Inactivo`).

Acciones: el botón **Buscar actividades** en el encabezado abre el modal con las actividades existentes; **Limpiar** restablece el formulario; **Guardar** se utiliza al crear una nueva actividad; **Guardar cambios** y **Eliminar** se muestran al editar una existente.

### 4.5 Mantenimientos (plantillas)

**Ruta:** Maestros → Mantenimientos

Define plantillas de mantenimiento aplicables a una máquina. Estas plantillas se usan en la Programación y en las Órdenes de Servicio. Los campos son: ID mantenimiento (por ejemplo `MT001`), Nombre (por ejemplo `Mantenimiento Preventivo`), Descripción (por ejemplo `Cambio de piezas periódicas`), Código Máquina (por ejemplo `M001`), Tiempo en días (periodicidad recomendada, por ejemplo `30`) y Tipo Mantenimiento (`Preventivo`, `Reactivo` o `Correctivo`).

Acciones: la lupa abre el modal de mantenimientos; **Guardar** registra o actualiza la plantilla; **Eliminar** borra la plantilla.

### 4.6 Operarios

**Ruta:** Maestros → Operarios

Registro del personal técnico autorizado para ejecutar mantenimientos. Los campos obligatorios son Nombre, Apellido, Cédula y Cargo. Los campos opcionales son Especialidad, Teléfono y Email. El campo Estado permite marcar al operario como `Activo` o `Inactivo`.

Acciones: **Buscar operario** abre el listado de operarios existentes; **Limpiar** vacía el formulario; **Guardar** registra o actualiza; **Eliminar** borra el operario. Se recomienda, en lugar de eliminar a un operario que ya no trabaja en la empresa, cambiar su estado a Inactivo para preservar el historial.

### 4.7 Tipos de Mantenimiento

**Ruta:** Maestros → Tipos de Mantenimiento

Catálogo de clasificaciones. En esta versión los tipos se manejan como valores fijos dentro de los formularios de Mantenimientos, Actividades y Órdenes de Servicio, por lo que no se requiere configuración adicional. Los valores disponibles son: Preventivo (mantenimiento planeado, rutinas periódicas), Correctivo (reparación de un fallo identificado) y Reactivo (atención inmediata ante una falla detectada en operación).

---

## 5. Módulo TRANSACCIONES

Las transacciones representan el ciclo operativo diario del mantenimiento. Se ejecutan sobre la información de los maestros previamente configurados.

### 5.1 Programación de Mantenimientos

**Ruta:** Transacciones → Programación Mantenimientos

Permite crear la agenda de mantenimientos preventivos a partir de las plantillas registradas en el maestro Mantenimientos. Los campos son: ID Programación (se asigna automáticamente al guardar y es de solo lectura), ID Mantenimiento (obligatorio, referencia al maestro), Fecha Inicio (obligatoria, primera ejecución), Frecuencia en días (obligatoria, cada cuánto se repite, por ejemplo `30`), Última Fecha (fecha del último mantenimiento realizado), Próxima Fecha (calculada automáticamente a partir de Fecha Inicio y Frecuencia, de solo lectura) y Estado (`Activo` o `Inactivo`).

Debajo del formulario se muestra un bloque resumen de solo lectura con la información del mantenimiento vinculado: Nombre, Código Máquina, Tipo, Ciclo base y Descripción.

Acciones: el botón **Buscar programación** en el encabezado abre el modal con las programaciones existentes; **Limpiar** vacía el formulario; **Crear Programación** o **Guardar Cambios** según se trate de una nueva o una existente; el botón **Crear orden de servicio**, disponible cuando hay una programación cargada, salta directamente al formulario de Órdenes de Servicio con los datos prellenados; **Eliminar** borra la programación.

Flujo recomendado: diligencie ID Mantenimiento, Fecha Inicio y Frecuencia, verifique la Próxima Fecha calculada por el sistema y pulse **Crear Programación**. Cuando llegue la fecha programada, abra la programación y pulse **Crear orden de servicio** para generar la orden con los datos ya cargados.

### 5.2 Órdenes de Servicio

**Ruta:** Transacciones → Órdenes de Servicio

Es la transacción central del módulo y representa una intervención puntual sobre una máquina. El encabezado contiene: Código Orden (obligatorio, por ejemplo `ORD-001`), Código Máquina (obligatorio, con botón **Buscar máquina** que despliega un selector inline), Fecha Inicio (obligatoria, en formato fecha y hora), Fecha Fin (opcional, en formato fecha y hora), Tipo de Mantenimiento (obligatorio: `Preventivo`, `Correctivo` o `Reactivo`) e ID Mantenimiento (obligatorio, referencia a la plantilla del maestro).

Sobre el formulario aparecen dos banners de contexto: el primero muestra el estado actual de la orden con un color distinto según el estado; el segundo aparece solo cuando la orden proviene de una programación, e indica "Orden basada en la programación #N - Nombre".

La sección Repuestos contiene una tabla con las columnas ID Repuesto, Nombre Repuesto (de solo lectura) y Cantidad. El botón **Agregar repuesto** añade una fila a la tabla; el botón **Buscar** dentro de cada fila despliega un selector inline para filtrar los repuestos por ID o nombre; el botón con la X retira la fila correspondiente. La tabla siempre debe tener al menos una fila.

La sección Operarios contiene la lista de operarios asignados a la orden. El botón **Agregar operario** añade un nuevo slot; el botón **Buscar** despliega un selector inline para localizar operarios por ID o nombre; el botón con la X retira el operario.

Las acciones disponibles cambian según el estado de la orden. Cuando es una orden nueva sin guardar solo aparece el botón **Crear Orden**. En estado Creada (1) están disponibles **Guardar Cambios**, **Activar** y **Eliminar**. En estado Activa (2) aparecen **Pausar**, **Finalizar** y **Cancelar**. En estado Pausada (3) están **Guardar Cambios**, **Activar** y **Cancelar**. En estado Cancelada (5) solo se muestra **Eliminar**. El botón **Limpiar** vacía el formulario para iniciar una nueva orden, y el botón **Buscar orden** en el encabezado abre el modal con las órdenes existentes.

Flujo recomendado: pulse **Buscar orden** si va a modificar una orden existente, o diligencie un código nuevo; use **Buscar máquina** para asociar la máquina; complete los campos del encabezado; agregue los repuestos y operarios necesarios con sus respectivos selectores; pulse **Crear Orden**. Cuando comience la intervención, pulse **Activar**. Si la intervención se interrumpe temporalmente, pulse **Pausar**, y para retomarla, pulse **Activar** nuevamente. Al concluir la intervención, pulse **Finalizar**.

### 5.3 Transacción de Mantenimientos

**Ruta:** Transacciones → Mantenimientos

Permite asignar actividades y causas a un mantenimiento existente, definiendo el detalle operativo de su ejecución. La pantalla se divide en tres bloques.

El primer bloque, Mantenimiento, es de solo lectura. El usuario selecciona el mantenimiento a configurar pulsando el botón **Buscar mantenimiento** en el encabezado, lo cual abre un modal con detalle. Una vez seleccionado, el sistema carga automáticamente el ID, Código Máquina, Tipo de Mantenimiento, Frecuencia Base y Descripción. En la parte superior del bloque aparece una etiqueta "Mantenimiento #ID" que indica la selección activa.

El segundo bloque, Actividades, permite la asignación múltiple de actividades. La tabla contiene las columnas Nombre actividad (con un selector con lupa por fila que abre el modal del maestro Actividades), Código (solo lectura), Orden (numérico, define la secuencia de ejecución), Tiempo en minutos (duración estimada), Obligatoria (checkbox), Tipo (heredado), Descripción (heredada), Activo (etiqueta Sí o No) y la columna de acción para retirar la fila. El botón **Agregar actividad** añade una fila y el contador "N seleccionadas" muestra el total. La tabla debe mantener al menos una fila.

El tercer bloque, Causas, permite la asignación múltiple de causas con un esquema similar. La tabla contiene Nombre causa (con lupa por fila), Código, Tipo, Descripción, Activo y la acción para retirar la fila. El botón **Agregar causa** añade una fila y el contador "N seleccionadas" muestra el total.

Acciones: **Limpiar** restablece toda la pantalla; **Guardar asignación** se utiliza cuando es una asignación nueva, mientras que **Guardar cambios** aparece al editar una asignación existente.

Flujo recomendado: pulse **Buscar mantenimiento** y seleccione el mantenimiento que desea configurar; en la tabla de Actividades agregue tantas filas como sea necesario, escogiendo cada actividad con la lupa y ordenándolas mediante el campo Orden; marque Obligatoria cuando la actividad no pueda omitirse; en la tabla de Causas agregue las causas asociadas; finalmente pulse **Guardar asignación**.

### 5.4 Bitácora de Planta

**Ruta:** Transacciones → Bitácora de Planta

Es una vista de solo lectura que muestra el historial cronológico de acciones ejecutadas por los usuarios del módulo, con fines de auditoría y trazabilidad. La tabla tiene las columnas Fecha (en formato dd/MM/yyyy HH:mm), Código Usuario, Nombre Usuario, Módulo desde el que se ejecutó la acción, Acción (tipo de operación) y Mensaje (detalle de la operación).

El botón **Actualizar**, en la parte superior derecha de la tabla, recarga el listado desde el servidor. Mientras carga, el sistema muestra el mensaje "Cargando bitácora...". Si ocurre un error, este se muestra en línea sobre la tabla. Esta vista debe consultarse periódicamente para revisar quién, cuándo y desde qué módulo ejecutó cada operación crítica.

---

## 6. Panel lateral: Mensajes y Asistente IA

El panel lateral derecho cumple dos funciones. Por defecto muestra el historial de mensajes del sistema (operaciones realizadas, errores, validaciones), actualizado en tiempo real. Al pulsar el botón con el signo de interrogación se abre el Asistente IA SizeSoft, un chatbot integrado al cual se le pueden formular preguntas en lenguaje natural (por ejemplo, "¿Cómo creo una orden de servicio?"). El usuario escribe la pregunta en el cuadro de texto inferior, pulsa el botón de envío o la tecla Enter, y el asistente responde con formato Markdown (negrillas, listas, enlaces). Mientras procesa la respuesta se muestra un indicador con tres puntos. El asistente consulta una base de conocimiento del producto y permite resolver dudas operativas sin salir de la aplicación. Para volver a la vista de mensajes basta con pulsar nuevamente el botón con el signo de interrogación.

---

## 7. Notificaciones y mensajes del sistema

El sistema utiliza tres tipos de notificación. Las notificaciones de éxito confirman que una operación se completó correctamente. Las notificaciones de error indican que faltan datos o que ocurrió un problema, y siempre incluyen el detalle del mensaje. Las notificaciones informativas aparecen en el panel lateral derecho y quedan registradas en el historial. Cualquier notificación flotante se cierra con el botón X.

---

## 8. Buenas prácticas

Configure primero los maestros (máquinas y partes, repuestos, operarios, actividades, causas y plantillas de mantenimiento) antes de operar las transacciones. Programe los mantenimientos preventivos y, llegada la fecha, utilice el botón Crear orden de servicio desde la programación para evitar reescribir datos. En la Transacción de Mantenimientos, ordene las actividades con el campo Orden para reflejar la secuencia real de ejecución y marque como obligatorias aquellas que no puedan omitirse. Utilice códigos consistentes en toda la operación; los prefijos `M` para máquinas, `A` para partes, `ORD-` para órdenes, `CM-` para causas y `MT` para mantenimientos facilitan la búsqueda posterior. Finalice las órdenes terminadas para conservar limpio el listado de órdenes activas. Inactive los registros (operarios, programaciones, actividades) en lugar de eliminarlos, para preservar el historial. Consulte periódicamente la Bitácora de Planta para auditar la operación. No comparta su clave, y use siempre el botón Salir al terminar la jornada. Apóyese en el Asistente IA cuando tenga dudas operativas puntuales.

---

## 9. Preguntas frecuentes

**¿Qué pasa si olvido mi contraseña?** Contacte al administrador del sistema. Por seguridad, las claves no son recuperables desde la pantalla de Login.

**Apareció un campo de Código de seguridad, ¿qué hago?** Aparece tras varios intentos fallidos o cuando hay sesiones activas. Solicite el código al administrador y dispone de tres minutos antes de que expire, según indica el contador en pantalla.

**¿Para qué sirve el campo Compañía en el login?** Identifica la empresa dentro del ERP multi-compañía. Use el código de cuatro caracteres asignado a su organización.

**Creé una orden pero quiero cambiar la máquina, ¿puedo hacerlo?** Sí, mientras la orden esté en estado Creada (1) o Pausada (3). Use el botón Buscar máquina para cambiarla y luego pulse Guardar Cambios. Una orden Activa no se debe modificar; primero debe pausarse.

**¿Por qué no aparece un repuesto al crear la orden?** Verifique que el repuesto exista en Maestros, Repuestos y que el ID Repuesto sea correcto. Use el selector inline Buscar para confirmar su existencia.

**Pasé de una programación a Crear Orden de Servicio, ¿se guarda la relación?** Sí. La orden mostrará un banner "Orden basada en la programación #N" y los campos quedarán prellenados automáticamente.

**¿Cómo elimino un operario que ya no trabaja en la empresa?** Lo recomendado es cambiar su Estado a Inactivo en lugar de eliminarlo, para preservar el historial de mantenimientos en los que participó.

**¿La aplicación funciona en celular?** Está optimizada para escritorio. Puede usarse en tabletas; en celulares la experiencia es limitada.

---


