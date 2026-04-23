espacio donde iran los requerimientos del proyecto

### LISTADO DE REQUERIMIENTOS

***

|Ingeniero de RQ| Usuario Funcional | Revisado | Fecha |
|-|-|-|-|
|Juan Diego Cruz|Abogado|--|--/--/--|

| Nro. | Descripción |
|--|--|
| 1. | El sistema debe permitir registrar abogados mediante un formulario que contenga los campos: nombres, apellidos, tipo de documento, número de documento, tarjeta profesional, correo electrónico, teléfono, especialidad, dirección y estado. El registro solo debe completarse cuando todos los campos obligatorios estén diligenciados correctamente. |
| 2. | El sistema debe permitir registrar clientes mediante un formulario que contenga los campos: tipo de documento, número de documento, nombres, apellidos, fecha de nacimiento, género, estado civil, dirección de residencia, ciudad o municipio, barrio, teléfono principal, teléfono secundario, correo electrónico, estrato socioeconómico, ingresos mensuales, ocupación, indicador de población vulnerable, tipo de población vulnerable, aceptación de Habeas Data y estado del usuario. El sistema debe validar que los campos obligatorios estén diligenciados, que el número de documento no exista previamente en la base de datos y que el registro solo se complete cuando toda la información sea válida. |
| 3. | El sistema debe permitir registrar un caso jurídico asociado a un cliente previamente registrado. El formulario del caso debe contener los campos: cliente asociado, abogado responsable, título del caso, descripción del caso, tipo de caso, fecha de creación y estado inicial. El sistema no debe permitir registrar un caso sin cliente asociado. |
| 4. | El sistema debe permitir editar el seguimiento de un caso jurídico existente. Cada seguimiento debe registrar la fecha del seguimiento, descripción del avance, observaciones y usuario responsable de la actualización. Los cambios realizados deben quedar asociados al caso jurídico correspondiente. |
| 5. | El sistema debe permitir registrar pagos asociados a un caso jurídico existente. Cada pago debe contener los campos: caso jurídico, fecha de pago, valor pagado, concepto del pago, medio de pago y observaciones. El sistema no debe permitir registrar pagos para casos jurídicos inexistentes. |
| 6. | El sistema debe permitir consultar un listado general de clientes registrados mostrando en una tabla los campos: nombres, apellidos, tipo de documento, número de documento, correo electrónico, teléfono principal y estado. Cada fila debe corresponder a un cliente único registrado en el sistema. |
| 7. | El sistema debe permitir consultar un listado general de casos jurídicos registrados mostrando en una tabla los campos: identificador del caso, cliente asociado, abogado responsable, título del caso, tipo de caso, estado y fecha de creación. Cada fila debe corresponder a un caso jurídico único registrado en el sistema. |
| 8. | El sistema debe permitir consultar un listado general de abogados registrados mostrando en una tabla los campos: nombres, apellidos, tipo de documento, número de documento, tarjeta profesional, correo electrónico, teléfono, especialidad y estado. Cada fila debe corresponder a un abogado único registrado en el sistema. |