## Supuestos
- Se asume que el método de inicio de sesión es externo al del correo institucional que la universidad provee.
- Se asume solo un rol maestro: Encargado, bajo este contexto quien este de turno será quien tenga acceso a la cuenta.
- Se asume un costo de reparo, sin embargo no se aplicará bajo este contexto. 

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
- El sistema debe solicitar al usuario su nombre, correo y contraseña para registrarse. Para iniciar sesión se solicita el correo y contraseña. Para que el solicitante pueda solicitar, debe estar registrado y debe hacerlo con tres días de anticipación y declarando el tiempo de uso, hasta una semana antes de devolverlo. El equipo debe figurar como en "Buen estado" para ser prestado. Adicionalmente, un encargado debe considerar aprobar o rechazar la solicitud, para que el solicitante pueda retirarlo en el plazo correspondiente.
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
- El usuario será capaz de ver la lista de equipos generar la solicitud de préstamo y ver el estado de esta, si está pendiente, rechazada o aprobada. También podrán revisar si tienen deudas, si tienen condición de estar inhabilitado y más.
- El encargado tiene la facultad 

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
#### Actividades de Verificación

1. **AV-01: Pruebas unitarias sobre el cálculo de penalizaciones por atraso**
   * **Objetivo:** Verificar que la función de cálculo de demora determine con los montos acumulados según los días hábiles de retraso y el costo de pérdida.
   * **Responsable:** Desarrollador Backend / Tester QA.
   * **Evidencia:** Pendiente :P.
   * **Resultado:** Pendiente :P.
   * **Conclusión:** pendiente.

2. **AV-02: Análisis estático de código y cumplimiento de estándares de estilo**
   * **Objetivo:** Inspeccionar el código fuente para detectar variables sin uso, funciones redundantes, imports obsoletos.
   * **Responsable:** Desarrollador de Software.
   * **Evidencia:** ss de Github con bug fixes
   * **Resultado:** Pendiente
   * **Conclusión:** Pendiente

3. **AV-03: Revisión de esquemas y consistencia de datos en almacenamiento**
   * **Objetivo:** Comprobar que la estructura de persistencia (planilla/BD) almacene los campos obligatorios (ID, fechas, roles y estados) bloqueando registros nulos o formatos inválidos.
   * **Responsable:** Administrador de Datos / Ingeniero de Software.
   * **Evidencia:** Script de validación de esquema y log de inserciones de prueba en la capa de datos y salida de pantalla por sistema.
   * **Resultado:** Se intentó registrar una solicitud con fecha inválida y el sistema no permitio ingresar esa solicitud.
   * **Conclusión:** Aprobado. La estructura garantiza la integridad y consistencia de los datos definidos en el alcance.

4. **AV-04: Pruebas de integración entre reservas y catálogo de inventario**
   * **Objetivo:** Verificar que al aprobarse una solicitud de préstamo, el estado del equipo pase automáticamente de "Disponible" a "Prestado" sin desfases de concurrencia.
   * **Responsable:** Tester de Integración.
   * **Evidencia:** Pendiente
   * **Resultado:** Pendiente
   * **Conclusión:** Pendiente

5. **AV-05: Inspección cruzada de código en autenticación**
   * **Objetivo:** Revisar que el algoritmo de inicio de sesión valide de forma segura el formato del correo y maneje excepciones ante credenciales inexistentes.
   * **Responsable:** Desarrollador Revisor / Compañero de equipo.
   * **Evidencia:** Pull Request en GitHub con comentarios de revisión técnica y aprobación formal registrada.
   * **Resultado:** Se identificó la falta de validación del dominio @gmail.com, se aplicó el parche correspondiente.
   * **Conclusión:** Aprobado. El módulo de inicio de sesión cumple con las restricciones de seguridad establecidas.

---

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
   * **Conclusión:** -

4. **VAL-04: Prueba de usabilidad ante concurrencia simulada**
   * **Objetivo:** Evaluar si dos personas intentando reservar el mismo equipo en simultáneo reciben retroalimentación clara sin provocar bloqueos inesperados.
   * **Responsable:** Tester de Usabilidad y 2 usuarios de prueba.
   * **Evidencia:** Grabación de pantalla y registro de respuestas del sistema ante solicitudes simultáneas.
   * **Resultado:** El primer usuario reservó el equipo con éxito; el segundo recibió una alerta clara indicando que el equipo ya no figuraba disponible, evitando duplicidades.
   * **Conclusión:** Aprobado. Resuelve de forma efectiva la problemática de falta de sincronización del proceso previo.

5. **VAL-05: Validación de sustitución operativa de la planilla histórica**
   * **Objetivo:** Comprobar que el encargado puede realizar todas las tareas habituales de su jornada (consultar vigentes, futuros y atrasados) únicamente utilizando la nueva aplicación.
   * **Responsable:** Encargado de Laboratorio.
   * **Evidencia:** Check-list de operaciones diarias del laboratorio validado punto por punto.
   * **Resultado:** El encargado confirmó que ya no requiere abrir la planilla manual externa ni coordinar préstamos por canales informales.
   * **Conclusión:** Aprobado. La solución cumple con ser una alternativa centralizada, confiable y adaptada a la operación real.

### Matriz de Trazabilidad

| ID requerimiento | Criterio de aceptación | Evidencia de implementación | Casos de prueba | Resultado |
| :--- | :--- | :--- | :--- | :--- |
| **RF-01** | CA-01 | `main.py -> solicitar_prestamo()` | - | Aprobado |
| **RF-02** | CA-02 | `main.py -> cancelar_solicitud(correo)` | - | Aprobado |
| **RF-03** | CA-03 | `access_user.py -> login_check(email, passw)` | - | Aprobado |
| **RF-04** | CA-04 | `access_user.py -> register_check(name, email, passw)` | - | Aprobado |
| **RF-05** | CA-05 | `access_solicitudes.py -> resolver_solicitud(correo)` | - | Aprobada |
| **RF-06** | CA-06 | `access_user.py -> cambiar_estado_usuario(correo,nuevo estado)` | - | Aprobado |
| **RF-07** | CA-07 | `access_item -> cambiar_estado(id,new_state)` | - | Aprobado |
| **RF-08** | CA-08 | `access_item -> mostrar_equipos()` | - | Aprobado |
| **RF-09** | CA-09 | `access_solicitudes.py -> calcular_deuda_demora_usuario(correo_usuario, tarifa_diaria)` | - | Aprobado |
| **RF-10** | CA-10 | `access_solicitudes.py -> resolver_solicitud(correo)` | -| Aprobado |



### 3.7. Estrategia y Ejecución de Pruebas

#### Matriz de Casos de Prueba (15 Casos)

Todo esto con el fin de corroborar los distintos ciclos de prueba.

| ID Caso | Categoría | Módulo / Función | Precondición | Pasos de Ejecución | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CP-01** | Funcional | `access_user.py` / `register`, `login`[cite: 3, 5] | El usuario no existe en `tabla_usuarios.csv`[cite: 3]. | 1. Seleccionar Registrarse (Opción 2)[cite: 5].<br>2. Ingresar datos válidos[cite: 3].<br>3. Iniciar sesión con las credenciales creadas[cite: 3, 5]. | • Nombre: `Pedro Pascal`<br>• Correo: `ppascal@usm.cl`<br>• Pass: `Clave1234` | Registro exitoso en CSV con tipo `solicitante` y estado `H`[cite: 3]; inicio de sesión exitoso reconociendo rol[cite: 3, 5]. | Registro completado con éxito e ingreso a menú de solicitante[cite: 3, 5]. | **-** |
| **CP-02** | Funcional | `access_item.py` / `mostrar_equipos`[cite: 1, 5] | Solicitante autenticado[cite: 3, 5]; existen equipos en estado `BE` y `ME` en la BD[cite: 1]. | 1. Ingresar a la interfaz de solicitante[cite: 5].<br>2. Seleccionar "Ver y solicitar equipo" (Opción 1)[cite: 5]. | Rol: Solicitante (`encargado=False`)[cite: 1, 5]. | Despliega únicamente equipos en estado `BE` que no tengan solicitudes activas[cite: 1]. | Solo se listan equipos disponibles en buen estado[cite: 1]. | **-** |
| **CP-03** | Funcional | `access_solicitudes.py` / `solicitar_equipo`[cite: 2, 5] | Solicitante habilitado (`H`) sin solicitudes activas previas[cite: 2, 3, 5]. | 1. Seleccionar equipo disponible (`BE`)[cite: 1, 2].<br>2. Ingresar fecha de inicio y devolución válidas[cite: 2].<br>3. Confirmar la solicitud[cite: 2]. | • ID Equipo: `1`<br>• F. Inicio: `31/08/2026`<br>• F. Fin: `04/09/2026`<br>• Confirmación: `Y`[cite: 2] | Se inserta una nueva fila en `tabla_solicitudes.csv` con estado `P`[cite: 2]. | Solicitud creada con ID autoincremental y estado `P`[cite: 2]. | **-** |
| **CP-04** | Funcional | `access_solicitudes.py` / `resolver_solicitud`[cite: 2, 5] | Encargado autenticado[cite: 3, 5]; existe una solicitud en estado `P`[cite: 2]. | 1. Ingresar al menú de encargado[cite: 5].<br>2. Seleccionar "Aprobar/Rechazar solicitudes"[cite: 5].<br>3. Seleccionar ID y aprobar (`A`)[cite: 2]. | • ID Solicitud: `1`<br>• Confirmación: `Y`<br>• Nuevo estado: `A`[cite: 2] | El estado de la solicitud se actualiza a `A` en `tabla_solicitudes.csv`[cite: 2]. | La solicitud cambia a estado `A` exitosamente[cite: 2]. | **-** |
| **CP-05** | Funcional | `access_solicitudes.py` / `cancelar_solicitud`[cite: 2, 5] | Solicitante autenticado con una solicitud en estado `P`[cite: 2, 3, 5]. | 1. Seleccionar "Cancelar solicitud"[cite: 5].<br>2. Confirmar cancelación[cite: 2].<br>3. Ingresar contraseña correcta[cite: 2, 3]. | • Confirmación: `Y`<br>• Contraseña: `hola1234`[cite: 2] | La solicitud pasa a estado `C` en `tabla_solicitudes.csv`[cite: 2]. | Estado actualizado a `C` y mensaje de confirmación por consola[cite: 2]. | **-** |
| **CP-06** | Borde | `fecha.py` / `compare_date_past`[cite: 2, 4] | Fecha base del sistema fijada en `25/08/2026`[cite: 4]. | 1. Solicitar préstamo con fecha de inicio exactamente en el límite mínimo de 3 días hábiles[cite: 2, 4]. | Fecha inicio: `28/08/2026` (exactamente 3 días hábiles)[cite: 4] | El sistema valida y acepta la fecha sin rechazo[cite: 2, 4]. | Fecha aceptada: `Fecha inicial registrada exitosamente`[cite: 4]. | **-** |
| **CP-07** | Borde | `fecha.py` / `compare_date_future`[cite: 2, 4] | Fecha inicial válida fijada en `28/08/2026`[cite: 2, 4]. | 1. Solicitar fecha de devolución exactamente en el límite máximo permitido de 7 días (1 semana)[cite: 2, 4]. | Fecha fin: `04/09/2026` (7 días después)[cite: 2, 4] | El sistema reconoce la fecha como parte del rango válido y la registra[cite: 2, 4]. | Fecha final aceptada y confirmada[cite: 2, 4]. | **-** |
| **CP-08** | Borde | `access_solicitudes.py` / `calcular_deuda_demora`[cite: 2] | Solicitud activa con fecha de término pactada[cite: 2]. | 1. Ejecutar cálculo entregando el equipo en la misma fecha límite (`fecha_entrega == fecha_fin`)[cite: 2]. | • F. Fin: `2026-08-30`<br>• F. Real: `2026-08-30`<br>• Tarifa: `$2.000`[cite: 2] | Retorna `dias_atraso: 0`, `monto_deuda: 0` y estado `"A tiempo"`[cite: 2]. | Diccionario retornado con deuda `$0` y estado `"A tiempo"`[cite: 2]. | **-** |
| **CP-09** | Borde | `access_solicitudes.py` / `calcular_deuda_demora`[cite: 2] | Solicitud activa con entrega 1 día posterior a la fecha pactada[cite: 2]. | 1. Ejecutar cálculo con retraso unitario[cite: 2]. | • F. Fin: `2026-08-30`<br>• F. Real: `2026-08-31`<br>• Tarifa: `$2.000`[cite: 2] | Retorna `dias_atraso: 1`, `monto_deuda: 2000` y estado `"Con atraso"`[cite: 2]. | Cálculo exacto de 1 día de mora con monto `$2.000`[cite: 2]. | **-** |
| **CP-10** | Negativo | `access_user.py` / `login_check`[cite: 3, 5] | Usuario no registrado o credenciales erróneas[cite: 3]. | 1. Intentar iniciar sesión con correo no registrado[cite: 3, 5].<br>2. Intentar iniciar sesión con contraseña incorrecta[cite: 3, 5]. | • Caso A: `noexiste@usm.cl` / `1234`<br>• Caso B: `lala@usm.cl` / `wrongpass`[cite: 3] | Deniega acceso, retorna `(False, False)` y solicita reingreso de credenciales[cite: 3, 5]. | Muestra mensaje de error y no permite el ingreso a la interfaz[cite: 3, 5]. | **-** |
| **CP-11** | Negativo | `access_user.py` / `register`[cite: 3, 5] | Módulo de registro abierto[cite: 3, 5]. | 1. Ingresar formato de correo inválido[cite: 3].<br>2. Ingresar contraseña insegura (sin números o < 8 caracteres)[cite: 3]. | • Correo: `correo_invalido.com`<br>• Pass: `sololetra`[cite: 3] | El regex rechaza la entrada y solicita el ingreso nuevamente sin persistir datos[cite: 3]. | Muestra alerta de validación y bloquea el avance[cite: 3]. | **-** |
| **CP-12** | Negativo | `fecha.py` / `compare_date_past`[cite: 2, 4] | Fecha base actual: `25/08/2026`[cite: 4]. | 1. Intentar registrar una fecha inicial en el pasado o con solo 1 día de anticipación[cite: 2, 4]. | • Fecha A: `20/08/2026`<br>• Fecha B: `26/08/2026`[cite: 4] | Sistema detecta infracción de fecha mínima y rechaza la entrada[cite: 2, 4]. | Despliega mensaje de error indicando fecha mínima permitida[cite: 4]. | **-** |
| **CP-13** | Combinado / Romper Supuestos | `access_solicitudes.py` / `have_solicitud_correo`, `access_user.py`[cite: 2, 3, 5] | Usuario con estado `"I"` (Inhabilitado) o que ya tiene una solicitud `"P"`, `"A"` o `"D"`[cite: 2, 3, 5]. | 1. Intentar solicitar un equipo teniendo una reserva previa o estando inhabilitado[cite: 2, 3, 5]. | Correo con solicitud activa: `lala@usm.cl`[cite: 2] | El sistema bloquea el acceso al catálogo y notifica la restricción[cite: 2, 3, 5]. | Bloqueo exitoso: *"Usted ya posee una solicitud en espera..."*[cite: 2]. | **-** |
| **CP-14** | Combinado / Romper Supuestos | `access_item.py` / `confirmar_equipo`, `have_solicitud_id_equipo`[cite: 1, 2] | Equipo en estado `"ME"` (Mal estado) o ya asignado a una solicitud activa[cite: 1, 2]. | 1. Forzar ingreso del ID de un equipo dañado o no disponible mediante entrada manual[cite: 1, 2]. | ID Equipo: `2` (Estado `ME` o con solicitud previa)[cite: 1, 2] | `confirmar_equipo()` retorna `False` e impide la creación de la solicitud[cite: 1, 2]. | Muestra alerta: `"< Por favor ingrese un ID válido >"`[cite: 2]. | **-** |
| **CP-15** | Escenario Completo (E2E) | Flujo Integral del Sistema[cite: 1, 2, 3, 4, 5] | Base de datos limpia e inicializada[cite: 1, 2, 3]. | 1. Registro de usuario[cite: 3, 5].<br>2. Login solicitante[cite: 3, 5].<br>3. Reserva de equipo[cite: 2, 5].<br>4. Login encargado[cite: 3, 5].<br>5. Aprobación de solicitud[cite: 2, 5].<br>6. Verificación de cálculo de mora[cite: 2, 5]. | Flujo completo de datos válidos a través de `main.py`[cite: 5]. | Transición consistente de estados a través de todos los módulos (`Registro` $\rightarrow$ `P` $\rightarrow$ `A` $\rightarrow$ `Cálculo de Deuda`)[cite: 2, 3]. | Flujo end-to-end completado con integridad de datos en todos los CSVs[cite: 1, 2, 3]. | **-** |