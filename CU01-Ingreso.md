### Almacenar un destino de viaje
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Nataly Vargas - 29-03-22 |
| Nombre | Registro Parqueadero |
| Descripción | Hacer un registro para el ingreso de 30 motos se debe registrar la fecha y hora de la entrada para así calcular cuanto debe pagar. |
| Datos entrada| Identificación, placa, fecha y hora de ingreso. |
| Datos salida| Mensaje "Su moto se registro exitosamente" |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup|![image](https://user-images.githubusercontent.com/102613047/164411079-3d925a88-fac9-4254-8c76-dd847b42539c.png)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada que son placa, fecha, hora e identificación |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de Registro|
