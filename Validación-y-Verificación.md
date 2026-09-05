## Introducción
Trabajo enfocado en la validación y validación a través de la realización de una *tarea*. con el fin de entender las bases de la prueba de software. A través de la definición de requisitos incompletos, nosotros desarrollamos un sistema enfocado en el préstamo de equipo para alumnos universitarios. Este sistema busca suplir de una lógica que permita la solicitud ordenada de equipo, con un encargado, quien será el responsable de aceptar, rechazar u otras acciones referente a las solicitudes.

Con esto en mente, nosotros estaremos desarrollando en los problemas principales que conlleva tener requisitos incompletos, así como el desarrollo de la lógica de negocio y la implementación del sistema, incluyendo testing asociado al propio sistema, considerando un entendimiento de la verificación y validación a través de todo el proceso de esta tarea. Con todo esto dicho procedemos con este trabajo.

## Supuestos
- Se asume que el método de inicio de sesión es externo al del correo institucional que la universidad provee.
- Se asume solo un rol maestro: Encargado, bajo este contexto quien este de turno será quien tenga acceso a la cuenta.
- Se asume un costo de reparo, sin embargo no se aplicará bajo este contexto.
- Se asume que el cálculo correcto de fechas (EJ: usar la fecha actual) se verá cuando se tenga que subir a producción
---

## Análisis de requerimientos
### Ambigüedades, vacíos, riesgos o conflictos
"*Consultar préstamos vigentes, futuros y atrasados.*" - "*Registrar personas autorizadas.*" - "*Registrar y consultar equipos.*" - "*Consultar préstamos vigentes, futuros y atrasados.*" - "*Registrar entregas, devoluciones y cancelaciones.*"
- \[**Riesgo**] El traslado de datos de la planilla a una base de datos podría generar perdidas de datos o traer errores de antemano, por lo que podría existir la posibilidad de volver a ingresar inventario.
- \[**Vacío**] Ausencia de la existencia de restricciones o reglas que el sistema deba seguir, para permitir préstamos de los solicitantes.
- \[**Vacío**] Se desconoce la estructura que, la base de datos del sistema, deba utilizar para almacenar la información, así como la información o tipo de dato, que debe almacenar cada variable en particular.
- \[**Vacío/Riesgo**] ¿Cómo el sistema actuará conforme a la pérdida de un equipo?

"*Aprobar o rechazar solicitudes.*" - "*Solicitar la reserva o préstamo de uno o más equipos.*"
- \[**Riesgo**] Bajo la existencia de varios encargados, puede existir respuesta de una misma solicitud al mismo tiempo. Para eso, el sistema requiere de aplicar una forma de resolver ese tipo de problema.
- \[**Vacío**] No considera si el rechazo o aprobación le acompaña un comentario, alguna información sobre los plazos o de algún mensaje que permita saber al solicitante, que su solicitud tuvo respuesta.
- \[**Vacío**] No existe un límite, a lo que conlleva al tiempo, donde un solicitante puede tener un equipo prestado.

"*Proteger el acceso mediante inicio de sesión.*"
- \[**Vacío**] No considera el uso de inicios de sesión a través de cuentas externas (ej: Google, cuenta institucional).

"*simple, confiable, que evite problemas con los prestamos*"
- \[**Ambigüedad**] ¿Qué es "simple"? Esto no puede medirse de manera objetiva, por lo que los significados varían dependiendo de la persona y necesita un consenso de antemano.
- \[**Ambigüedad**] ¿A qué "problemas" se refiere? Es necesario especificar si se trata de un problema que apunte a un apartado en particular, o si es solamente una forma de decir que se quieren evitar errores de software, lo cual es repetitivo mencionarlo debido al significado de "confiable".
### ¿Preguntas que realizaría al cliente?
- ¿Cuántas personas estarán como encargados, hay otra distinción de rol?
- ¿Se ocuparan cuentas, como la de Google o institucional, para iniciar sesión?
- ¿Está dispuesto a los gastos dedicados al software?
- ¿A qué se refiere con que el sistema sea simple? ¿Y confiable? ¿Y que evite problemas con los préstamos?
- ¿Qué tan masivo es el uso y peticiones que recibe actualmente?
- Detálleme las condiciones del préstamo, y que cosas actualmente pide al usuario para pedir un préstamo. ¿Existe algo que quiera cambiar de lo que se anota en la planilla actualmente?
- ¿Existen medidas a tomar en caso de perdida o daños a un equipo? ¿Existen penalizaciones a los solicitantes para este tipo de casos u otros?

### Reglas del negocio
**Exclusiones**
- El sistema no se encargara de gestionar los pagos, per implementará una forma de calcular la deuda. Cada solicitante deberá formalmente arreglar con el encargado la forma de pago, básicamente, el programa no ofrecerá la facultad de pagar por internet.
- El sistema no buscará implementar una integración directa con el portal universitario, por lo que funcionará como una aplicación externa.
- El sistema estará desarrollado de tal forma que el tiempo puede ajustarse, con el fin de facilitar pruebas necesarias. Con ello, la modificación de los estados a través del tiempo no se implementará, dejando ese rol al encargado.

**Reglas de negocio**
- El usuario debe existir en los registros para solicitar un préstamo, así como estar habilitado por el sistema.
- Si el usuario se atrasa, tiene un monto fijo de penalización asociado a la cantidad de días de atraso respecto al ultimo día que debería haberlo entregado.
- El usuario no puede pedir mas de 1 equipo, y solo puede cancelar su préstamo mientras esta en espera a ser aprobado. Una vez aprobado o rechazado, no se podrá solicitar hasta que la solicitud quede como finalizada.
- El usuario solicitante debe pedir con antelación un equipo (Idealmente 3 o más días de antelación) y su solicitud debe ser aprobada por el encargado.
- El usuario solicitante puede tener máximo una semana el equipo, siendo acordada la fecha de devolución por el mismo usuario, a través de las posibilidades que otorga el sistema.
- Solo figurara una deuda existente siempre y cuando presente un atraso de fecha y la solicitud sea cambiada a D de deuda manualmente en la terminal con el programa..

**Alcance**
- El usuario será capaz de ver la lista de equipos generar la solicitud de préstamo y ver el estado de esta, si está pendiente, rechazada o aprobada. También podrán revisar si tienen deudas, si tienen condición de estar inhabilitado y más.
- El encargado tiene la facultad de ver y modificar los estados de los equipos, usuarios y solicitudes. También posee el poder para inhabilitar a usuarios solicitantes.

**Criterios de Aceptación**

- `CA-01`: *Dado* que un solicitante, *cuando* quiera un equipo que este disponible para usar y lo seleccione para "solicitar préstamo", *entonces* el sistema mostrará por consola "Solicitud Realizada" generando y registrando la solicitud en la planilla de solicitudes.  
- `CA-02`: *Dado* que un solicitante, *cuando* quiera cancelar una solicitud y esté seguro de hacerlo, *entonces* el sistema mostrará por consola "Solicitud cancelada" mientras que internamente la solicitud figure con un cambio de Cancelada.
- `CA-03`: *Dado* que un solicitante, *cuando* quiera iniciar sesión e ingrese un correo inexistente, *entonces* el sistema mostrará por consola "Vuelve a ingresar correo y contraseña" invalidando su inicio de sesión.
- `CA-04`: *Dado* que un solicitante, *cuando* quiera registrarse e ingrese correo y contraseñas válidos, *entonces* el sistema mostrará por consola "Bienvenido nombre_usuario, ahora puedes solicitar préstamos." ingresando así los datos necesarios en la planilla de usuarios.
- `CA-05`: *Dado* que un encargado, *cuando* quiera aprobar una solicitud y seleccione esta para aprobarla, *entonces* el sistema mostrará por consola "Se ha aprobado la solicitud de nombre_usuario", cambiando el dato del estado de la solicitud del usuario en la planilla de solicitudes.
- `CA-06`: *Dado* que un encargado, *cuando* quiera prohibir a un usuario de hacer préstamos y lo seleccione, *entonces* el sistema mostrará por consola "Se ha inhabilitado las solicitudes de nombre_usuario", inhabilitando al dicho usuario en la planilla de usuarios.
- `CA-07`: *Dado* que un encargado, *cuando* quiera cambiar el estado de un equipo y lo seleccione, entonces el *sistema* mostrará por consola "Se ha cambiado el estado de nombre_equipo", cambiando el estado de dicho equipo en la planilla de equipos.
- `CA-08`: *Dado* que un solicitante, *cuando* quiera solicitar un préstamos y quiera ver la lista de equipos y seleccione esta opción, *entonces* el sistema mostrará detalladamente por consola la lista de equipos utilizando la planilla de equipos.
- `CA-09`: *Dado* que un solicitante, *cuando* quiera ver el estado de su deuda o si quiere ver si tiene deuda, si seleccione esta opción, *entonces* el sistema mostrará la deuda que posee y, si no posee, que no tiene deuda.
- `CA-10`: *Dado* que un solicitante, *cuando* quiera solicitar un préstamos y escoja una opción válida, *entonces* el sistema le preguntará la fecha de inicio y finalización del préstamo.
## Verificación y Validación
Considerando el sistema y los requisitos dados, la información resulta ser subjetiva para cada miembro y, aunque en el equipo se llegue a un consenso, esta idea del sistema puede diferir con lo que se quería originalmente. Esto produce un problema de **verificación**, ya que no sabemos si realmente la aplicación funciona de forma correcta.

Considerando los requisitos dados, no podemos saber a ciencia cierta si el sistema puede resolver las restricciones esperadas. Por esto mismo, como equipo, lo único que podemos hacer es llegar a una idea relativa, respecto a situaciones similares de la realidad. Esto produce un problema de **validación**, ya que no sabemos si los requisitos dados harán que el sistema resuelva el problema de forma correcta.

A continuación, teniendo en cuenta la diferencia entre validación y verificación, podemos definir las siguientes actividades.
#### Actividades de Verificación

1. **AV-01: Pruebas unitarias sobre el cálculo de penalizaciones por atraso**
   * **Objetivo:** Verificar que la función de cálculo de demora determine con los montos acumulados según los días hábiles de retraso y el costo de pérdida.
   * **Responsable:** Desarrollador Backend / Tester QA.
   * **Evidencia:** Se adjunta con su caso de prueba aprobado en el archivo Suitcase de prueba. C2
   * **Resultado:** Aprobado
   * **Conclusión:** Se logra verificar que el cálculo para casos donde el dia figure como 1 dia de atraso en adelante, esto solo aplica para las solicitudes que figuren con D en el estado.

2. **AV-02: Análisis estático de código y cumplimiento de estándares de estilo**
   * **Objetivo:** Inspeccionar el código fuente para detectar variables sin uso, funciones redundantes, imports obsoletos.
   * **Responsable:** Desarrollador de Software.
   * **Evidencia:** Logs de Bug Fixes y commits verificados que resuelven estos problemas de variables sin usar.
   * **Resultado:** Codigo limpio, ordenado y facil de encontrar en caso de arreglar erorres.
   * **Conclusión:** Genera una diferencia tener orden en el código y entender que uso para luego quitar lo innecesario.

3. **AV-03: Revisión de esquemas y consistencia de datos en almacenamiento**
   * **Objetivo:** Comprobar que la estructura de persistencia (planilla/BD) almacene los campos obligatorios (ID, fechas, roles y estados) bloqueando registros nulos o formatos inválidos.
   * **Responsable:** Administrador de Datos / Ingeniero de Software.
   * **Evidencia:** Script de validación de esquema y log de inserciones de prueba en la capa de datos y salida de pantalla por sistema.
   * **Resultado:** Se intentó registrar una solicitud con fecha inválida y el sistema no permitió ingresar esa solicitud.
   * **Conclusión:** Aprobado. La estructura garantiza la integridad y consistencia de los datos definidos en el alcance.

4. **AV-04: Pruebas de integración entre reservas y catálogo de inventario**
   * **Objetivo:** Verificar que al aprobarse una solicitud de préstamo, se genere el cambio y que el solicitante pueda ver el estado de su solicitud.
   * **Responsable:** Tester de Integración.
   * **Evidencia:** Se adjunta con su caso de prueba aprobado en el archivo Suitcase de prueba C2
   * **Resultado:** El solicitante desde su lado luego de ver el caso de prueba, puede ver su solicitud con el estado modificado.
   * **Conclusión:** La dinámica entre el encargado y solicitante funciona

5. **AV-05: Inspección cruzada de código en autenticación**
   * **Objetivo:** Revisar que el algoritmo de inicio de sesión valide de forma segura el formato del correo y maneje excepciones ante credenciales inexistentes.
   * **Responsable:** Desarrollador Revisor / Compañero de equipo.
   * **Evidencia:** Pull Request en GitHub con comentarios de revisión técnica y aprobación formal registrada.
   * **Resultado:** Se identificó la falta de validación del dominio @gmail.com, se aplicó el parche correspondiente.
   * **Conclusión:** Aprobado. El módulo de inicio de sesión cumple con las restricciones de seguridad establecidas.

#### Actividades de Validación
*(Foco externo con el usuario: ¿Estamos construyendo el sistema que el laboratorio realmente necesita?)*

1. **VAL-01: Prueba de Aceptación de Usuario (UAT) del flujo de reserva con estudiantes**
   * **Objetivo:** Validar que un usuario pueda registrarse, consultar la lista de equipos disponibles y enviar una solicitud con 3 días de anticipación de forma autónoma.
   * **Responsable:** Analista de Requisitos / Facilitador de pruebas.
   * **Evidencia:** Salida por sistema de consola
   * **Resultado:** Generación de registro e inserción de los datos en el csv.
   * **Conclusión:** Aprobado. El flujo de solicitud resulta intuitivo, comprensible y funcional para el perfil solicitante.

2. **VAL-02: Demostración guiada (*Walkthrough*) con el Encargado del Laboratorio**
   * **Objetivo:** Presentar al encargado el panel de administración de solicitudes para validar si la información provista es suficiente para decidir aprobaciones o rechazos.
   * **Responsable:** Jefe de Proyecto / Encargado de Laboratorio.
   * **Evidencia:** Acta de reunión de retroalimentación con la lista de acuerdos y observaciones del cliente.
   * **Resultado:** El encargado expresó conformidad con el flujo, pero solicitó visualizar el correo del solicitante directamente en la fila de aprobación.
   * **Conclusión:** Aprobado con observaciones. Se incorpora la columna de correo para satisfacer la necesidad operativa.

3. **VAL-03: Simulación de caso de borde: Devolución con demora**
   * **Objetivo:** Validar junto al encargado que el flujo de registro cobro de multa e inhabilitación sean configurables.
   * **Responsable:** Encargado de Laboratorio y Analista QA.
   * **Evidencia:** Registro de prueba de escenario con captura del cálculo de penalización presentado al encargado.
   * **Resultado:** El sistema aplicó la multa y el encargado confirmó que el monto calculado coincide con el arancel de demora.
   * **Conclusión:** La Lógica del sistema de penalización funciona.

4. **VAL-04: Prueba de usabilidad ante equipos en mal estado**
   * **Objetivo:** Evaluar si es posible solicitar un equipo en mal estado.
   * **Responsable:** Tester de Usabilidad.
   * **Evidencia:** No es posible ya que la plataforma de solicitudes solo aprueba y muestra equipos en buen estado.
   * **Resultado:** El primer usuario intento acceder a las solicitudes para encontrar un equipo en mal estado, no fue posible desde los privilegios de su cuenta.
   * **Conclusión:** Aprobado. Resuelve de forma efectiva y evita el problema de acceso de seguridad a la bd en el archivo.

5. **VAL-05: Validación de sustitución operativa de la planilla histórica**
   * **Objetivo:** Comprobar que el encargado puede realizar todas las tareas habituales de su jornada (consultar vigentes, futuros y atrasados) únicamente utilizando la nueva aplicación.
   * **Responsable:** Encargado de Laboratorio.
   * **Evidencia:** Check-list de operaciones diarias del laboratorio validado punto por punto.
   * **Resultado:** El encargado puede ver todas las opciones que fueron pactadas inicialmente sin intervención de una aplicación de 3ros.
   * **Conclusión:** Aprobado. La solución cumple con ser una alternativa centralizada, confiable y adaptada a la operación real.

---
## Implementación
[Link del código](https://github.com/Koffy04/Pruebas-de-Software/tree/a37641a64fa6e19b05fcf2be46bba1b16c0eaa82/Tarea_1_PS)

---
## Estados y reglas del préstamo
<img width="1920" height="1080" alt="P1" src="https://github.com/user-attachments/assets/27453222-03af-402f-915d-41a13dcaeb06" />
<img width="1920" height="1080" alt="P2" src="https://github.com/user-attachments/assets/1e4114e8-5784-423e-85b7-541205de56af" />


---
### Matriz de Trazabilidad

| ID requerimiento | Criterio de aceptación | Evidencia de implementación | Casos de prueba | Resultado |
| :--- | :--- | :--- | :--- | :--- |
| **RF-01** | CA-01 | `main.py -> solicitar_prestamo()` | 2 | Aprobado |
| **RF-02** | CA-02 | `main.py -> cancelar_solicitud()` | 2 | Aprobado |
| **RF-03** | CA-03 | `access_user.py -> login_check(email, passw)` | 1 | Aprobado |
| **RF-04** | CA-04 | `access_user.py -> register_check(name, email, passw)` | 1 | Aprobado |
| **RF-05** | CA-05 | `access_solicitudes.py -> resolver_solicitud()` | 1 | Aprobada |
| **RF-06** | CA-06 | `access_user.py -> cambiar_estado_usuario(correo,nuevo estado)` | 1 | Aprobado |
| **RF-07** | CA-07 | `access_item -> cambiar_estado(id,new_state)` | 1 | Aprobado |
| **RF-08** | CA-08 | `access_item -> mostrar_equipos()` | 2 | Aprobado |
| **RF-09** | CA-09 | `access_solicitudes.py -> calcular_deuda_demora_usuario()` | 2 | Aprobado |
| **RF-10** | CA-10 | `access_solicitudes.py -> resolver_solicitud()` | 2 | Aprobado |


---
## Estrategia y Ejecución de Pruebas

#### Matriz de Casos de Prueba (15 Casos)

Todo esto con el fin de corroborar los distintos ciclos de prueba, la tabla es representativa del ultimo ciclo de prueba (5to ciclo).

| ID Caso | Categoría | Módulo / Función | Precondición | Pasos de Ejecución | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CP-01** | Funcional | `access_user.py` / `register`, `login` | El usuario no existe en `tabla_usuarios.csv`. | 1. Seleccionar Registrarse (Opción 2).<br>2. Ingresar datos válidos.<br>3. Iniciar sesión con las credenciales creadas. | • Nombre: `Pedro Pascal`<br>• Correo: `ppascal@usm.cl`<br>• Pass: `Clave1234` | Registro exitoso en CSV con tipo `solicitante` y estado `H`; inicio de sesión exitoso reconociendo rol. | Registro completado con éxito e ingreso a menú de solicitante. | **Aprobado** |
| **CP-02** | Funcional | `access_item.py` / `mostrar_equipos` | Solicitante autenticado; existen equipos en estado `BE` y `ME` en la BD. | 1. Ingresar a la interfaz de solicitante.<br>2. Seleccionar "Ver y solicitar equipo" (Opción 1). | Rol: Solicitante (`encargado=False`). | Despliega únicamente equipos en estado `BE` que no tengan solicitudes activas. | Solo se listan equipos disponibles en buen estado. | **Aprobado** |
| **CP-03** | Funcional | `access_solicitudes.py` / `solicitar_equipo` | Solicitante habilitado (`H`) sin solicitudes activas previas. | 1. Seleccionar equipo disponible (`BE`).<br>2. Ingresar fecha de inicio y devolución válidas.<br>3. Confirmar la solicitud. | • ID Equipo: `1`<br>• F. Inicio: `31/08/2026`<br>• F. Fin: `04/09/2026`<br>• Confirmación: `Y` | Se inserta una nueva fila en `tabla_solicitudes.csv` con estado `P`. | Solicitud creada con ID autoincremental y estado `P`. | **Aprobado** |
| **CP-04** | Funcional | `access_solicitudes.py` / `resolver_solicitud` | Encargado autenticado; existe una solicitud en estado `P`. | 1. Ingresar al menú de encargado.<br>2. Seleccionar "Aprobar/Rechazar solicitudes".<br>3. Seleccionar ID y aprobar (`A`). | • ID Solicitud: `1`<br>• Confirmación: `Y`<br>• Nuevo estado: `A` | El estado de la solicitud se actualiza a `A` en `tabla_solicitudes.csv`. | La solicitud cambia a estado `A` exitosamente. | **Aprobado** |
| **CP-05** | Funcional | `access_solicitudes.py` / `cancelar_solicitud` | Solicitante autenticado con una solicitud en estado `P`. | 1. Seleccionar "Cancelar solicitud".<br>2. Confirmar cancelación.<br>3. Ingresar contraseña correcta. | • Confirmación: `Y`<br>• Contraseña: `hola1234` | La solicitud pasa a estado `C` en `tabla_solicitudes.csv`. | Estado actualizado a `C` y mensaje de confirmación por consola. | **Aprobado** |
| **CP-06** | Borde | `fecha.py` / `compare_date_past` | Fecha base del sistema fijada en `25/08/2026`. | 1. Solicitar préstamo con fecha de inicio exactamente en el límite mínimo de 3 días hábiles. | Fecha inicio: `28/08/2026` (exactamente 3 días hábiles) | El sistema valida y acepta la fecha sin rechazo. | Fecha aceptada: `Fecha inicial registrada exitosamente`. | **Aprobado** |
| **CP-07** | Borde | `fecha.py` / `compare_date_future` | Fecha inicial válida fijada en `28/08/2026`. | 1. Solicitar fecha de devolución exactamente en el límite máximo permitido de 7 días (1 semana). | Fecha fin: `04/09/2026` (7 días después) | El sistema reconoce la fecha como parte del rango válido y la registra. | Fecha final aceptada y confirmada. | **Aprobado** |
| **CP-08** | Borde | `access_solicitudes.py` / `calcular_deuda_demora` | Solicitud activa con fecha de término pactada. | 1. Ejecutar cálculo entregando el equipo en la misma fecha límite (`fecha_entrega == fecha_fin`). | • F. Fin: `2026-08-30`<br>• F. Real: `2026-08-30`<br>• Tarifa: `$2.000` | Retorna `dias_atraso: 0`, `monto_deuda: 0` y estado `"A tiempo"`. | Diccionario retornado con deuda `$0` y estado `"A tiempo"`. | **Aprobado** |
| **CP-09** | Borde | `access_solicitudes.py` / `calcular_deuda_demora`| Solicitud activa con entrega 1 día posterior a la fecha pactada. | 1. Ejecutar cálculo con retraso unitario. | • F. Fin: `2026-08-30`<br>• F. Real: `2026-08-31`<br>• Tarifa: `$2.000` | Retorna `dias_atraso: 1`, `monto_deuda: 2000` y estado `"Con atraso"`. | Cálculo exacto de 1 día de mora con monto `$2.000`. | **Aprobado** |
| **CP-10** | Negativo | `access_user.py` / `login_check` | Usuario no registrado o credenciales erróneas. | 1. Intentar iniciar sesión con correo no registrado.<br>2. Intentar iniciar sesión con contraseña incorrecta. | • Caso A: `noexiste@usm.cl` / `1234`<br>•  | Deniega acceso, retorna `(False, False)` y solicita reingreso de credenciales. | Muestra mensaje de error y no permite el ingreso a la interfaz. | **Aprobado** |
| **CP-11** | Negativo | `access_user.py` / `register` | Módulo de registro abierto. | Ingresar contraseña insegura (sin números o < 8 caracteres). | • Correo: `correo_invalido.com`<br>• Pass: `sololetra` | El regex rechaza la entrada y solicita el ingreso nuevamente sin persistir datos. | Muestra alerta de validación y bloquea el avance. | **Aprobado** |
| **CP-12** | Negativo | `fecha.py` / `compare_date_past` | Fecha base actual: `25/08/2026`. | 1. Intentar registrar una fecha inicial en el pasado o con solo 1 día de anticipación. | • Fecha A: `20/08/2026`<br>• Fecha B: `26/08/2026` | Sistema detecta infracción de fecha mínima y rechaza la entrada. | Despliega mensaje de error indicando fecha mínima permitida. | **Aprobado** |
| **CP-13** | Combinado / Romper Supuestos | `access_solicitudes.py` / `have_solicitud_correo`, `access_user.py` | Usuario con estado `"I"` (Inhabilitado) o que ya tiene una solicitud `"P"`, `"A"` o `"D"`. | 1. Intentar solicitar un equipo teniendo una reserva previa o estando inhabilitado. | Correo con solicitud activa: `lala@usm.cl`| El sistema bloquea el acceso al catálogo y notifica la restricción. | Bloqueo exitoso: *"Usted ya posee una solicitud en espera..."*. | **Aprobado** |
| **CP-14** | Combinado / Romper Supuestos | `access_item.py` / `confirmar_equipo`, `have_solicitud_id_equipo` | Equipo en estado `"ME"` (Mal estado) o ya asignado a una solicitud activa. | 1. Forzar ingreso del ID de un equipo dañado o no disponible mediante entrada manual. | ID Equipo: `2` (Estado `ME` o con solicitud previa) | `confirmar_equipo()` retorna `False` e impide la creación de la solicitud. | Muestra alerta: `"< Por favor ingrese un ID válido >"`. | **Aprobado** |
| **CP-15** | Escenario Completo (E2E) | Flujo Integral del Sistema| Base de datos limpia e inicializada. | 1. Registro de usuario.<br>2. Login solicitante.<br>3. Reserva de equipo.<br>4. Login encargado.<br>5. Aprobación de solicitud.<br>6. Verificación de cálculo de mora. | Flujo completo de datos válidos a través de `main.py`. | Transición consistente de estados a través de todos los módulos (`Registro` $\rightarrow$ `P` $\rightarrow$ `A` $\rightarrow$ `Cálculo de Deuda`). | Flujo end-to-end completado con integridad de datos en todos los CSVs. | **Aprobado** |

### Planilla de testing
[Testing_Tarea1_PS.xlsx](https://github.com/user-attachments/files/31856793/Testing_Tarea1_PS.xlsx)

---
## Uso de inteligencia Artificial (IA)
- En esta tarea, se uso IA generativa. En específico **Gemini** con el fin de responder dudas, referente a conceptos de la materia, así como ideas de pruebas y corrección de errores en el código.
- Algunos ejemplos son la [siguiente conversación](https://share.gemini.google/s7HfJvTzSBTh) para entender conceptos
- Adicionalmente se utilizaron para crear estructuras y guias para realizar esta Wiki de la primera tarea, como la de matriz de trazabilidad y la tabla de casos de prueba.
- Otro ejemplo es una consulta sobre implementar la fecha global al código. El flujo de la conversación fue el siguiente:

`Yo`: "Hola. estoy creando un módulo de python en el cual hago cálculos de fecha, en base a una variable de fecha. Quiero operar en base a una fecha con el formato dado. Me puedes guiar en este proceso?"
`Gemini`: Para operar matemáticamente con fechas en formato de cadena de texto, necesitas convertir la variable a un objeto `datetime` nativo de Python, realizar el cálculo y luego devolverla a su formato de texto original.

Aquí tienes el código de tu módulo corregido y funcional:

```py
from datetime import datetime, timedelta

fecha_actual = "25/08/2026"

def plus_3days():
    # 1. Convertir el texto a un objeto datetime
    fecha_obj = datetime.strptime(fecha_actual, "%d/%m/%Y")
    
    # 2. Sumar los 3 días usando timedelta
    nueva_fecha_obj = fecha_obj + timedelta(days=3)
    
    # 3. Convertir el resultado de vuelta a texto con el mismo formato
    fecha_final = nueva_fecha_obj.strftime("%d/%m/%Y")
    
    return fecha_final

print(plus_3days()) # Salida: 28/08/2026
```
- Conforme a lo anterior. Se solicito ayuda de Gemini para resolver el cálculo de deuda, debido a la dificultad que suponía para nosotros calcular en base a fechas.


---

## Preguntas individuales

*¿Qué ambigüedad influyó más en el diseño y cómo la resolvieron?*
- **Jaime Donoso**: No hubo ninguna ambigüedad a mi parecer, quedo claro a mi parecer, aunque hay problemas de conceptos en el requisitos, como simple y confiable a mi parecer.
- **Dan González**: Cuando se mencionó en los requisitos la "simpleza" del sistema, me causó confusión en entender la escala de este sistema y su funcionalidad en el entorno universitario.

*¿Cuál fue la prueba más útil y qué riesgo permitió reducir?*
- **Jaime Donoso**: Pedir una solicitud reveló que si no lo hubiéramos hecho antes nos hubiera fallado toda la premisa principal del `main`.
- **Dan González**: La prueba de las fechas nos aseguró casos que, a mi parecer, son difíciles de detectar. Esto evita que se ingresen fechas inválidas que hagan un caos para cuando se trate de hacer una análisis de las solicitudes, como al estilo de las facturas.

*¿Qué fallo o comportamiento inesperado detectaron y cómo lo corrigieron? Si no encontraron fallos, justifiquen su confianza en las pruebas.*
- **Jaime Donoso**: En mi opinión, planteamos y definimos bien la lógica para no encontrarnos con algún error inesperado, a lo más fueron problemas de código, pero siempre todo dentro de lo que nosotros teníamos en mente de los posibles resultados esperados, nos dejábamos notas entre mi compañero y yo de lo que fallaba para seguir avanzando de manera interna. Si eran errores de código, el otro por su lado hacia un commit arreglándolo y así trabajábamos.
- **Dan González**: La lógica es en general buena. Pero algunos fallos burdos que provoqué me hicieron dar cuenta de lo complejo que puede ser implementar una "base de datos" con archivos csv. Por ejemplo, el modificar una columna de una fila específica suele ser poco trivial si no se usa una librería externa como `pandas`.

*¿Qué aporte de su compañero o compañera mejoró su trabajo? Incluyan evidencia.*
- **Jaime Donoso**: Mi amigo me enseñó mucho como el orden puede afectar el trabajo, al organizar las cosas permitía encontrar los errores más fácil, entonces de verdad aliviaba mucho, adicionalmente mi compañero trabajaba y aportaba mucho y permitía mantener un trabajo casi constante sin necesidad de estar preguntándole si había pasado algo y eso es valorable, siempre comunicábamos y comentábamos lo de otro por mensajes, adjuntamos ambos distintas imágenes de nuestros procesos.
- **Dan González**: Jaime me ayudó a tener una visión más clara de lo que se buscaba en el proyecto, lo que me permitió sentar las bases de la lógica del sistema. También me ayudó bastante con los casos de prueba, que es algo que yo no soy para nada bueno, y en entender la lógica del negocio, permitiéndome crear límites claros en el propio sistema.

¿Qué parte del sistema podría fallar todavía?
- **Jaime Donoso**: Creo que sería mas por parte del uso, más de alguna vez alguien se le olvidará como funciona toda la lógica y fallará pero no por no haberlo programado o algo malo, si no por mal usuario.
- **Dan González**: Siento que el error humano puede causar problemas que el sistema no está preparado para soportar, como el cambio del estado de un solicitante de forma errónea o mal intencionada, que pueda provocar inconsistencia en la información y, por ende, en errores logísticos dentro del sistema.

¿Qué aprendieron sobre la diferencia entre verificar y validar?
- **Jaime Donoso**: Verificar involucra mucho que exista, validar significa que lo que se espera de algo, sea validado, esa es mi experiencia, entender que hay cosas que involucran un apartado más técnico y lo otro el resultado de lo que se entrega después de lo técnico
- **Dan González**: Que realmente son bastantes complementarias entre sí. Donde, si verificas algo, estás cerca de validarlo en muchos casos. Pero también es importante saber que eso puede estar erróneo, sobre todo en un proceso donde los requisitos no quedan bien claros.

---
## Pruebas de trabajo en equipo
Se adjuntan algunas capturas de conversaciones y pruebas que demuestran que hubo trabajo conjunto y en equipo
<img width="937" height="490" alt="image" src="https://github.com/user-attachments/assets/89440e1e-561c-44f7-a323-718aaacc0563" />
<img width="350" height="162" alt="image2" src="https://github.com/user-attachments/assets/3c5f660b-7eee-439a-8f87-8918e1db46a1" />
<img width="543" height="563" alt="image3" src="https://github.com/user-attachments/assets/4a5716fe-8af8-42de-a119-4e99e486b918" />
<img width="1080" height="1697" alt="image4" src="https://github.com/user-attachments/assets/7bc5feb0-02f4-4cc3-bed3-100b3200976c" />
