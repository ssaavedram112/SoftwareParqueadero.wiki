## Retirar vehículo del parqueadero
### Identificación 
|Campo|Información|
|--------|------------------------|
|Actor|Salomon Saavedra - 22/04/2021|
|Nombre|Retirar vehículo del parqueadero.|
|Descripción|Retirar los vehículos del parqueadero y así el sistema cambia la disponibilidad del parqueadero de manera automática. Se deben solicitar los datos de la placa del vehículo, el nombre del propietario y el tipo del vehículo (automóvil o moto) y también aparecerá el botón “Salir” para sacarme del panel sin crear ni modificar nada.|
|Datos entrada|Placa, Nombre de Propietario, Tipo de Vehículo.|
|Datos salida|Factura del vehículo.|
|Requerimiento base|RF_008|
|Precondiciones|Los campos "Placa" y "Nombre de Propietario" deben estar completados correctamente y el "Tipo de Vehículo" seleccionado.|
|PostCondiciones|N/A.|
|Mockup|![CU_01](https://user-images.githubusercontent.com/79289635/115794517-b9f08600-a393-11eb-9b88-445bad8408c1.jpg))|

### Flujo
|Autor|Sistema|
|--------|------------------------|
|1. Ejecutar la aplicación.|   |
|2. Ingresar los datos solicitados y dar clic en el botón "Retirar".|3. Mostrar una ventana donde se vea el mensaje "El vehículo ha sido retirado correctamente.|

### Excepciones
|Paso|Solución|
|--------|------------------------|
|1. Ejecutar la aplicación.|   |
|2. Falta que llene algunos datos solicitados para retirar el vehículo.|3. Mostrar una nueva ventana donde vea un mensaje indicándole que no es posible retirar el vehículo por falta de información.|