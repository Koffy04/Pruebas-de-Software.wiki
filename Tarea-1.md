## Supuestos
- Se asume que el método de inicio de sesión es externo al del correo institucional que la universidad provee.
- Se asume solo un rol maestro: Encargado, bajo este contexto quien este de turno será quien tenga acceso a la cuenta.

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
### Requerimientos mejorados
- El sistema debe solicitar al usuario su nombre, correo y contraseña para registrarse. Para iniciar sesión se solicita el correo y contraseña. Para que el solicitante pueda solicitar, debe estar registrado y debe hacerlo con tres días de anticipación y declarando el tiempo de uso, hasta una semana antes de devolverlo. El equipo debe figurar como en "Óptimo" para ser prestado. Adicionalmente, un encargado debe considerar aprobar o rechazar la solicitud, para que el solicitante pueda retirarlo en el plazo correspondiente.
### Reglas del negocio
**Exclusiones**
- El sistema no se encargara de gestionar los pagos, ni tampoco los implementará, así como la lógica de penalización monetaria, en caso de existir, y un calculo del monto, respecto a lo anterior. Cada solicitante deberá formalmente arreglar con el encargado la forma de pago, básicamente, el programa no ofrecerá la facultad de pagar por internet.
- El sistema no buscará implementar una integración directa con el portal universitario, por lo que funcionará como una aplicación externa.

**Reglas de negocio**
- El usuario debe existir en los registros para solicitar un préstamo.
- Si el usuario se atrasa, tiene un monto fijo de penalización asociado a la cantidad de días de atraso respecto al ultimo día que debería haberlo entregado.
- El usuario no puede pedir mas de 1 equipo, y solo puede cancelar su préstamo mientras esta en espera a ser aprobado.
- El usuario debe pedir con antelación un equipo y su solicitud debe ser aprobada.

**Alcance**
- El usuario será capaz de ver la lista de equipos y el estado del equipo, generar la solicitud de préstamo y ver el estado de esta, si es rechazada o aprobada. Ellos pueden ver si tienen deuda, multa y si son aptos para solicitar préstamo.

El Encargado será capaz de ver las solicitudes por los equipos y usuarios, además de aceptar o rechazar solicitudes, adicionalmente puede ver y modificar la situación de los usuarios.

**Criterios de Aceptación**

- CA-01 Dado que un estudiante (usuario), cuando quiera un equipo que este disponible para usar y lo seleccione para 
"solicitar préstamo" entonces, el sistema mostrará por consola "Solicitud Realizada" generando y registrando la solicitud en la planilla de solicitudes.  
- CA-02 Dado que un estudiante (usuario), cuando quiera cancelar una solicitud y esté seguro de hacerlo entonces, el sistema mostrará por consola "Solicitud cancelada" mientras que internamente la solicitud figure con un cambio de Cancelada.
- CA-03 Dado que un estudiante (usuario), cuando quiera iniciar sesión e ingrese un correo inexistente entonces, el sistema mostrará por consola "Vuelve a ingresar correo y contraseña" invalidando su inicio de sesión.
- CA-04 Dado que un estudiante (usuario), cuando quiera registrarse e ingrese correo y contraseñas válidos entonces el sistema mostrará por consola "Bienvenido nombre_usuario, ahora puedes solicitar préstamos." ingresando así los datos necesarios en la planilla de usuarios.
- CA-05 Dado que un encargado, cuando quiera aprobar una solicitud y seleccione esta para aprobarla, entonces el sistema mostrará por consola "Se ha aprobado la solicitud de nombre_usuario", cambiando el dato del estado de la solicitud del usuario en la planilla de solicitudes.
- CA-06 Dado que un encargado, cuando quiera prohibir a un usuario de hacer préstamos y lo seleccione, entonces el sistema mostrará por consola "Se ha inhabilitado las solicitudes de nombre_usuario", inhabilitando al dicho usuario en la planilla de usuarios.
- CA-07 Dado que un encargado, cuando quiera cambiar el estado de un equipo y lo seleccione, entonces el sistema mostrará por consola "Se ha cambiado el estado de nombre_equipo", cambiando el estado de dicho equipo en la planilla de equipos.
- CA-08 Dado que un usuario, cuando quiera solicitar un préstamos y quiera ver la lista de equipos y seleccione esta opción, entonces el sistema mostrará detalladamente por consola la lista de equipos utilizando la planilla de equipos.

## Verificación y Validación

Considerando el sistema y los requisitos dados, la información resulta ser subjetiva para cada miembro y, aunque en el equipo se llegue a un consenso, esta idea del sistema puede diferir con lo solicitado originalmente. Esto produce un problema de **verificación**, ya que no sabemos si realmente la aplicación funciona conforme a los requisitos.

Considerando los requisitos dados, no podemos saber a ciencia cierta si el sistema puede resolver las restricciones esperadas. Por esto mismo, como equipo, lo único que podemos hacer es llegar a una idea relativa, respecto a situaciones similares de la realidad. Esto produce un problema de **validación**, ya que no sabemos si los requisitos dados harán que el sistema resuelva el problema de forma completa.

A continuación, teniendo en cuenta la diferencia entre validación y verificación, podemos definir las siguientes actividades.

### Actividades de verificación

### Actividades de validación


### Matriz de Trazabilidad

| ID requerimiento | Criterio de aceptación | Evidencia de implementación | Casos de prueba | Resultado |
| :--- | :--- | :--- | :--- | :--- |
| **RF-01** | CA-01 | `main.py -> solicitar_prestamo()` | CP-01 | Aprobado |
| **RF-02** | CA-02 | `main.py -> cancelar_solicitud()` | CP-02 | Aprobado |
| **RF-03** | CA-03 | `auth.py -> login()` | CP-03 | Aprobado |
| **RF-04** | CA-04 | `auth.py -> registrar_usuario()` | CP-04 | Aprobado |
| **RF-05** | CA-05 | `admin.py -> aprobar_solicitud()` | CP-05 | Aprobado |
| **RF-06** | CA-06 | `admin.py -> inhabilitar_usuario()` | CP-06 | Aprobado |
| **RF-07** | CA-07 | `inventario.py -> cambiar_estado()` | CP-07 | Aprobado |
| **RF-08** | CA-08 | `inventario.py -> consultar_catalogo()` | CP-08 | Aprobado |
| **RF-09** | CA-09 | `prestamos.py -> calcular_multa()` | CP-09 | Aprobado |
| **RF-10** | CA-10 | `prestamos.py -> registrar_devolucion()` | CP-10 | Aprobado |