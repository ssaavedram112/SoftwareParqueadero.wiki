## Buscar registros de automóviles y motocicletas.
### Identificación 
|Campo|Información|
|--------|------------------------|
|Actor|Salomon Saavedra - 22/04/2021|
|Nombre|Buscar registros de automóviles y motocicletas.|
|Descripción|Buscar el registro de los automóviles y motocicletas que ingresan al parqueadero en un día en específico, mostrándome también la factura de cada uno en la pantalla por si algún cliente desea saber información o solicitar la factura de ese día.|
|Datos entrada|Placa, Nombre de Propietario, Fecha, Tipo de Vehículo.|
|Datos salida|Factura; Placa, Nombre de Propietario, Fecha, Tipo de Vehículo, Valor a Pagar.|
|Requerimiento base|RF_002|
|Precondiciones|Los campos Placa y Nombre de Propietario deben estar completados correctamente y el Tipo de Vehículo seleccionado.|
|PostCondiciones|Muestra en pantalla la opción de elegir el tipo de vehículo, placa, nombre del propietario y elegir la fecha.|
|Mockup|![CU_01](https://user-images.githubusercontent.com/79289635/115794517-b9f08600-a393-11eb-9b88-445bad8408c1.jpg))|

### Flujo
|Autor|Sistema|
|--------|------------------------|
|1. Ejecutar la aplicación.|   |
|2. Ingresar los datos solicitados y dar clic en el botón "Buscar".|3. Mostrar una ventana donde se vea la respectiva factura.|

### Excepciones
|Paso|Solución|
|--------|------------------------|
|1. Ejecutar la aplicación.|   |
|2. Falta que llene algunos datos solicitados para que muestre la factura.|3. Mostrar una nueva ventana donde vea un mensaje indicándole que no es posible mostrar la factura por falta de informacion.|