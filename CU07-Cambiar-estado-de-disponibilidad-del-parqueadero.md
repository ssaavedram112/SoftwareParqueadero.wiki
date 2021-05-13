## Cambiar estado de disponibilidad del parqueadero
### Identificación 
|Campo|Información|
|--------|------------------------|
|Actor|Salomon Saavedra - 22/04/2021|
|Nombre|Cambiar estado de disponibilidad del parqueadero.|
|Descripción|Cambiar el estado a ocupado de un espacio que se encuentre disponible del parqueadero, realizar cada vez que ingrese un vehículo. Esto se debe dar gracias a un botón “Ingresar” que abre un nuevo panel donde se solicita; nombre completo del propietario, placa del vehículo, tipo de vehículo, la hora de entrada se debe tomar por sistema y número de teléfono en caso de emergencia. En el panel debe haber un botón de aceptar y cancelar, en caso de aceptar se debe agregar a una lista de vehículos que se encuentran dentro del parqueadero junto con la posición del parqueadero que ocupó y en caso de cancelar debe sacarme del panel sin crear ni modificar nada.|
|Datos entrada|Placa, Nombre de Propietario, Fecha, Tipo de Vehículo y Número de Emergencia.|
|Datos salida|Factura; Posición en el parqueadero que ocupa el vehículo.|
|Requerimiento base|RF_001|
|Precondiciones|Los campos Placa, Nombre de Propietario y Número de Teléfono deben estar completados correctamente y el Tipo de Vehículo seleccionado.|
|PostCondiciones|N/A.|
|Mockup|![CU_01](https://user-images.githubusercontent.com/79289635/115794517-b9f08600-a393-11eb-9b88-445bad8408c1.jpg))|

### Flujo
|Autor|Sistema|
|--------|------------------------|
|1. Ejecutar la aplicación.|   |
|2. Ingresar los datos solicitados y dar clic en el botón "Ingresar".|3. Mostrar una ventana donde se vea la posición del vehículo ingresado.|

### Excepciones
|Paso|Solución|
|--------|------------------------|
|1. Ejecutar la aplicación.|   |
|2. Falta que llene algunos datos solicitados para que muestre la factura.|3. Mostrar una nueva ventana donde vea un mensaje indicándole que no es posible ingresar el vehículo por falta de información.|