### Almacenar un destino de viaje
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Nataly - 29-03-22 |
| Nombre | Salida Parqueadero |
| Descripción | Construir una aplicación para la gestion de un Parqueadero. Se cuenta con 30 espacios para parqueo de motos. Se desea registrar la entrada y salida de las motos. Los datos para ingreso son placa, fecha y hora del ingreso, identificacion del conductor. Para salir con la placa. . |
| Datos entrada|Placa |
| Datos salida| Mensaje "Puede retirar su moto con éxito" |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupparqueadero](https://user-images.githubusercontent.com/102613047/160956754-90f0f352-d8bd-4287-92b8-834042dd6ef9.png)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Registrar datos de salida que es la placa |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de Registro|