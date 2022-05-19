### Salida de la moto
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Nataly Vargas - 19-05-2022 |
| Nombre | Salida Parqueadero |
| Descripción |Se debe registrar la salida de la moto, para esto se requiere la placa e ingresar la hora de salida, para así calcular cuanto debe pagar. |
| Datos entrada| Placa, hora y fecha de salida. |
| Datos salida| Tiempo de la moto en el parqueadero y monto a pagar. |
| Actor | Usuario |
| Requerimiento  base  | RQ02|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup|![image](https://user-images.githubusercontent.com/102613047/164411426-510b8aaf-fef3-48c4-a965-6add8a500043.png)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Registrar datos de salida que es la placa, fecha y hora |
| | 5. Validar los datos|
| | 6. Mensaje "Debe pagar $ y puede retirar su moto con éxito" |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de Registro|