## Buscar clientes frecuentes
### Identificación 
|Campo|Información|
|--------|------------------------|
|Actor|Salomon Saavedra - 22/04/2021|
|Nombre|Buscar clientes frecuentes del parqueadero|
|Descripción|Buscar el historial de las veces que un automóvil ha ingresado al parqueadero con el número de la placa, trayendo la información de las facturas para cada ocasión que el vehículo ha ingresado. Con el fin de saber qué clientes son más frecuentes para brindar ofertas o posibles premiaciones en fechas especiales. Esta información se debe mostrar en esa misma interfaz visual.|
|Datos entrada|Placa y Tipo de Vehículo.|
|Datos salida|Factura; Descuentos disponibles y valor a pagar.|
|Requerimiento base|RF_001, RF_006|
|Precondiciones|El campo "Placa" debe estar completado correctamente y "Tipo de Vehículo" seleccionado.|
|PostCondiciones|Muestra en pantalla el descuento aplicado al valor a pagar del cliente frecuente.|
|Mockup|![CU_01](https://user-images.githubusercontent.com/79289635/115794517-b9f08600-a393-11eb-9b88-445bad8408c1.jpg))|

### Flujo
|Autor|Sistema|
|--------|------------------------|
|1. Ejecutar la aplicación.|   |
|2. Ingresar los datos solicitados y dar clic en el botón "Buscar".|3. Mostrar una ventana donde se vea el respectivo descuento.|

### Excepciones
|Paso|Solución|
|--------|------------------------|
|1. Ejecutar la aplicación.|   |
|2. Falta que llene algunos datos solicitados para que muestre la factura.|3. Mostrar una nueva ventana donde vea un mensaje indicándole que no es posible generar el descuento y verificar si es cliente frecuente por falta de información.|