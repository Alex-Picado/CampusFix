# Informe de pruebas de CampusFix en Android

**Fecha:** 28 de noviembre de 2026

**Versión:** CampusFix 1.1.1, compilación 2

**Commit:** [`b98e3be`](https://github.com/Alex-Picado/CampusFix/commit/b98e3be818146c65ffe359f0bf6d63fb4e590c6f)

**Instalador y procedimiento:** [Guía de evaluación Android](android_evaluation.md)

Usamos la APK del Proyecto 2 y cuentas de reportante, administrador y técnico. El caso #22 documenta la creación de un reporte. El caso #23 documenta la clasificación, la asignación, la atención y el cierre. Hicimos las pruebas en dos teléfonos POCO X6 Pro 5G+ (modelo `2311DRK48G`), ambos con Android 14.

## Resultados de las pruebas

La columna «Resultado» distingue lo que se observa en las capturas y los videos de lo que todavía hace falta comprobar. Ocultamos los datos personales en las evidencias que publicamos en el repositorio.

| Caso | Condiciones y pasos | Resultado esperado | Resultado observado | Evidencia |
| --- | --- | --- | --- | --- |
| 01 · Instalación y acceso | Instalar la APK, abrir CampusFix e iniciar sesión como reportante. | La app abre y muestra el inicio del reportante. | Instalamos la APK en los dos teléfonos. En el primero se ve la sesión de reportante. En el segundo se probó el caso #23 después de instalarla. Queda por confirmar si era una instalación desde cero. | [Inicio de reportante](evidence/android/01_android_instalacion_acceso.jpeg), [uso de la app en el segundo teléfono](evidence/android/07_android_incidencia_clasificada.jpg) |
| 02 · Registrar una incidencia | Como reportante, llenar el formulario, guardarlo y abrir el detalle. | La incidencia queda guardada con un número y estado **Reportada**. | Aparece la incidencia #22 con estado **Reportada**, categoría Agua y fontanería y ubicación Aula 4. | [Detalle del reporte](evidence/android/02_android_incidencia_reportada.jpeg) |
| 03 · Validar campos obligatorios | Dejar el título, la categoría y la ubicación vacíos e intentar guardar. | El formulario marca los campos obligatorios y evita el envío. | Aparecen los mensajes de validación para título, categoría y ubicación. El formulario permanece abierto. | [Validación del formulario](evidence/android/03_android_validacion_formulario.jpg) |
| 04 · Recuperar un borrador | Escribir un reporte, tocar **Guardar borrador**, cerrar la app y volver a abrir el formulario con la misma cuenta. | El formulario recupera los datos guardados. | La app confirma «Borrador guardado en este dispositivo». Al volver a abrir **Crear incidencia**, aparecen el título, la descripción, la categoría y la ubicación guardados. | [Video del borrador](evidence/android/04_android_borrador_recuperado.mp4) |
| 05 · Enviar sin conexión | Con el formulario completo, hacer el intento de guardado sin conexión. Luego conectar el teléfono y reintentar. | La app conserva los datos y avisa que el guardado sigue sin confirmarse. Al reintentar, debe aparecer una sola incidencia. | La app conserva el formulario, muestra «No se pudo confirmar el guardado» y ofrece **Reintentar guardado**. Tras recuperar la conexión, confirma la incidencia **#24**, «Recuperación». Al buscar «recuperación» por título, con todas las categorías, **Mis incidencias** muestra un solo resultado: la #24 en estado **Reportada**. | [Intento de envío](evidence/android/05_android_envio_sin_conexion.jpg), [reintento y confirmación](evidence/android/13_android_reintento_sin_duplicados.mp4), [búsqueda por título](evidence/android/14_android_busqueda_sin_duplicados.jpg) |
| 06 · Opciones del reportante | Entrar como reportante y revisar el menú y las acciones disponibles. | La cuenta puede gestionar sus reportes. Las opciones administrativas quedan fuera de su vista. | El video muestra el rol **Reportante** y el menú **Inicio**, **Mis incidencias** y **Mi perfil**. En el detalle y el historial del caso no aparecen los controles de clasificación ni asignación. La autorización del backend se cubre por separado en las pruebas de reglas. | [Video de permisos](evidence/android/06_android_permisos_reportante.mp4) |
| 07 · Clasificar una incidencia | Como administrador, abrir el caso #23 en **Gestión**, elegir la categoría y la prioridad, y confirmar la clasificación. | Se guardan los valores y la incidencia pasa a **En revisión**. | El detalle muestra **En revisión**, categoría Infraestructura y prioridad **Media**. | [Clasificación guardada](evidence/android/07_android_incidencia_clasificada.jpg) |
| 08 · Asignar a un técnico | Como administrador, elegir un técnico activo para el caso en revisión y confirmar la asignación. | El caso pasa a **Asignada** y el historial guarda la asignación. | El historial registra **Técnico asignado** y el cambio de **En revisión** a **Asignada**. | [Asignación en el historial](evidence/android/08_android_incidencia_asignada.jpg) |
| 09 · Iniciar atención y guardar un avance | Como técnico asignado, abrir el caso, iniciar la atención y guardar una descripción del avance. | El estado pasa a **En atención** y el texto queda en el historial. | Se ven los eventos **Atención iniciada** y **Avance registrado**, incluido el texto del avance. | [Avance en el historial](evidence/android/09_android_avance_registrado.jpg) |
| 10 · Registrar la solución | Como técnico y con el caso en atención, escribir la solución y confirmar. | El historial conserva la solución y el estado cambia a **Solución registrada**. | Se ve el evento **Incidencia resuelta**, el nuevo estado y la solución escrita por el técnico. | [Solución guardada](evidence/android/10_android_incidencia_resuelta.jpg) |
| 11 · Aceptar la solución y cerrar | Con una solución registrada, aceptarla como reportante y aprobar el cierre como administrador. | El historial registra la aceptación y la aprobación. El estado final es **Cerrada**. | El historial muestra **Solución aceptada por el reportante** y **Administración aprobó el cierre**. El estado final es **Cerrada**. | [Aceptación del reportante](evidence/android/11_android_incidencia_cerrada.jpg), [aprobación y cierre](evidence/android/12_android_incidencia_cerrada.jpeg) |

## Pruebas automatizadas relacionadas

El repositorio incluye [pruebas de reglas sobre los roles, las transiciones y el cierre](../tool/firestore_tests/incident_workflow.rules.test.mjs) y [pruebas de validación, persistencia del borrador y reintentos](../test/features/incidents/controllers/incident_report_controller_test.dart). Los resultados de esta revisión corresponden a las evidencias de Android de la tabla.

## Comprobaciones pendientes

- Anotar si en el segundo teléfono era la primera instalación de CampusFix.
- Registrar por separado las sesiones con personas externas al equipo y las comprobaciones de accesibilidad en el teléfono.
