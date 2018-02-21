
PrestaShop es una aplicación web e-commerce Open Source, ofrece una aplicación que provee el servicio de catálogos y carrito de compras, ofreciendo una herramienta útil tanto para clientes como para comerciantes. Está escrito en PHP, es personalizable, soporta ma mayoria de servicios de pago, cuenta con soporte para diferentes lenguajes y un agreadable diseño responsive.

## HERRAMIENTAS

Para la correcta instalación y funcionamiento de la aplicación, se necesita configurar un servidor web con PHP 5.4, MySQL 5.0, Apache :

![php](https://user-images.githubusercontent.com/21014467/36505447-8b86ee3c-1721-11e8-85ac-68547be31774.png)
![mysql](https://user-images.githubusercontent.com/21014467/36505462-9ae6c546-1721-11e8-90fb-62eb30e47fae.png)
![apache](https://user-images.githubusercontent.com/21014467/36505476-a4eea022-1721-11e8-92f3-5d914ec3ee8d.jpeg)


You will also need a database administration tool, such as phpMyAdmin, in order to create a database for PrestaShop. We recommend the Apache or Nginx web servers (check out our example Nginx configuration file).

## CASOS DE USO

### Marketplace

|	Código	|	Caso de uso	|	Modulo	|	Descripción	|
| ------------- | ------------- | ------------- |:-------------:| 
|	CU_PRESTASHOP_001	|	Visualizar productos destacados	|	Catálogo	|	Muestra en la pantalla principal los productos destacados	|
|	CU_PRESTASHOP_002	|	Consultar productos	|	Catálogo	|	Consulta todo el listado de productos del marketplace	|
|	CU_PRESTASHOP_003	|	Búsqueda en catálogo	|	Catálogo	|	Consulta por el nombre especificado del producto	|
|	CU_PRESTASHOP_004	|	Vista rápida de producto	|	Catálogo	|	Muestra una vista rápida con las características principales del producto y el boton de carrito de compras	|
|	CU_PRESTASHOP_005	|	Filtrar productos	|	Catálogo	|	Permite la realización de filtro dentro del catálogo, por diferentes criterios (dependiendo del tipo de producto) 	|
|	CU_PRESTASHOP_006	|	Ordenar productos	|	Catálogo	|	Permite ordenar la visualización de los productos por diferentes criterios (relevancia, nombre, precio) 	|
|	CU_PRESTASHOP_007	|	Consultar producto	|	Catálogo	|	Permite la visualización del producto con todas las especificaciones del mismo, incluyendo fotos adicionales, detalles y descripción del producto 	|
|	CU_PRESTASHOP_008	|	Añadir producto al carrito de compras	|	Carrito de compras	|	Permite añadir un producto al carrito de compras 	|
|	CU_PRESTASHOP_009	|	Eliminar producto al carrito de compras	|	Carrito de compras	|	Permite eliminar un producto al carrito de compras 	|
|	CU_PRESTASHOP_010	|	Modificar producto al carrito de compras	|	Carrito de compras	|	Permite modificar la cantidad de un producto dentro del carrito de compras 	|
|	CU_PRESTASHOP_011	|	Consultar productos en carrito de compras	|	Carrito de compras	|	Permite consultar los productos existentes en el carrito de compras 	|
|	CU_PRESTASHOP_012	|	Pagar compra	|	Pagos	|	Permite pagar los productos incluidos en el carrito de compras 	|
|	CU_PRESTASHOP_013	|	Ingresar datos personales y direcciones	|	Pagos	|	Ingresar datos personales y de direcciobes para realizar pago	|
|	CU_PRESTASHOP_014	|	Modificar datos personales	|	Pagos	|	Modificar datos personales para realizar pago	|
|	CU_PRESTASHOP_015	|	Modificar direcciones	|	Pagos	|	Permite modificar la/las direcciones registradas para realizar envio y facturación	|
|	CU_PRESTASHOP_016	|	Consultar método de envío	|	Pagos	|	Consulta los métodos de envío disponibles para la realización del envío del pedido al cliente 	|
|	CU_PRESTASHOP_017	|	Suscribirse a boletines	|	Subscripción	|	Permite suscribirse para recibir boletines con últimas noticias y promociones	|
|	CU_PRESTASHOP_018	|	Darse de baja de boletines	|	Subscripción	|	Permite dar de baja la subscripción para recibir boletines con últimas noticias y promociones	|


### Administración

|	Código	|	Caso de uso	|	Modulo	|	Descripción	|
| ------------- | ------------- | ------------- |:-------------:| 
|	CU_PRESTASHOP_ADMIN_001	|	Consultar listado de Pedidos	|	Pedidos	|	Consulta todo el histórico de pedidos del Marketplace	|
|	CU_PRESTASHOP_ADMIN_002	|	Consultar listado de facturas por fecha	|	Pedidos	|	Consulta en PDF de las facturas generadas en el Marketplace por fecha	|
|	CU_PRESTASHOP_ADMIN_003	|	Consultar listado de facturas por estado	|	Pedidos	|	Consulta en PDF de las facturas generadas en el Marketplace  por estado	|
|	CU_PRESTASHOP_ADMIN_004	|	Configurar opciones de factura	|	Pedidos	|	Configura las opciones de generación de factura en los pedidos de los clientes 	|
|	CU_PRESTASHOP_ADMIN_005	|	Agregar facturas por abono	|	Pedidos	|	Opción para agregar una nueva factura por abono	|
|	CU_PRESTASHOP_ADMIN_006	|	Listar facturas por abono agregadas	|	Pedidos	|	Se listan las facturas por abono agregadas.	|
|	CU_PRESTASHOP_ADMIN_007	|	Consultar listado de facturas por abono por fecha	|	Pedidos	|	Consulta en PDF de las facturas por abono generadas en el Marketplace por fecha	|
|	CU_PRESTASHOP_ADMIN_008	|	Configurar prefijo de la factura por abono	|	Pedidos	|	Opción de configuración de una factura por abono.	|
|	CU_PRESTASHOP_ADMIN_009	|	Consultar listado de albaranes realizados en el Marketplace por fecha	|	Pedidos	|	Consulta en PDF de los albaranes(Comprobantes de entrega del pedido) generados en el Marketplace por fecha	|
|	CU_PRESTASHOP_ADMIN_010	|	Configurar opciones de albarán	|	Pedidos	|	Configura las opciones de entrega de pedidos	|
|	CU_PRESTASHOP_ADMIN_011	|	Consultar listado de carritos de compra realizados en el Marketplace	|	Pedidos	|	Consulta el listado de carritos de compra 	|
|	CU_PRESTASHOP_ADMIN_012	|	Ver detalle de carrito de compras	|	Pedidos	|	Consulta del detalle de un carrito de compras seleccionado	|
|	CU_PRESTASHOP_ADMIN_013	|	Eliminar carrito de compras	|	Pedidos	|	Eliminar un carrito de compras seleccionado	|
|	CU_PRESTASHOP_ADMIN_014	|	Listar catalogo de productos existentes en el Marketplace	|	Catálogo	|	Lista de los productos existentes disponibles para mostrar en el Marketplace	|
|	CU_PRESTASHOP_ADMIN_015	|	Inactivar producto	|	Catálogo	|	Cambia el estado del producto a inactivo	|
|	CU_PRESTASHOP_ADMIN_016	|	Ver detalle del producto	|	Catálogo	|	Visualizar el detalle del producto	|
|	CU_PRESTASHOP_ADMIN_017	|	Actualizar producto	|	Catálogo	|	Actualiza la información de de un producto	|
|	CU_PRESTASHOP_ADMIN_018	|	Eliminar producto	|	Catálogo	|	Eliminar un producto del Marketplace	|
|	CU_PRESTASHOP_ADMIN_019	|	Duplicar producto	|	Catálogo	|	Crea un registro idéntico de un producto seleccionado	|
|	CU_PRESTASHOP_ADMIN_020	|	Agregar nuevo producto	|	Catálogo	|	Crea un nuevo producto en el Marketplace	|
|	CU_PRESTASHOP_ADMIN_021	|	Crear categoría	|	Catálogo	|	Crea una nueva categoría de productos	|
|	CU_PRESTASHOP_ADMIN_022	|	Listar categorías existentes	|	Catálogo	|	Muestra un listado de categorías definidas en el Marketplace	|
|	CU_PRESTASHOP_ADMIN_023	|	Eliminar categoría	|	Catálogo	|	Eliminar una categoría del Marketplace	|
|	CU_PRESTASHOP_ADMIN_024	|	Ver detalle de la categoría	|	Catálogo	|	Visualizar el detalle de una categoría seleccionada	|
|	CU_PRESTASHOP_ADMIN_025	|	Actualizar categoría	|	Catálogo	|	Actualizar una categoría seleccionada	|
|	CU_PRESTASHOP_ADMIN_026	|	Listar categorías sin productos relacionado	|	Catálogo	|	Listar categorías que no tienen ningún producto directamente asociado a la misma.	|
|	CU_PRESTASHOP_ADMIN_027	|	Listar productos sin inventario disponible	|	Catálogo	|	Listado de productos sin cantidades disponibles en el inventario para la venta	|
|	CU_PRESTASHOP_ADMIN_028	|	Listar productos inactivos	|	Catálogo	|	Listado de productos con estado inactivo	|
|	CU_PRESTASHOP_ADMIN_029	|	Listar productos sin imagen	|	Catálogo	|	Listado de productos sin imagen configurada	|
|	CU_PRESTASHOP_ADMIN_030	|	Listar productos sin descripción	|	Catálogo	|	Listado de productos sin descripción configurada	|
|	CU_PRESTASHOP_ADMIN_031	|	Listar productos sin precio	|	Catálogo	|	Listado de productos sin precio configurado	|
|	CU_PRESTASHOP_ADMIN_032	|	Listar atributos y características de una categoría	|	Catálogo	|	Muestra el listado de atributos configurados para una categoría, ejemplo: color, tamaño, composición	|
|	CU_PRESTASHOP_ADMIN_033	|	Ver detalle atributo	|	Catálogo	|	Ver el detalle de un atributo de una categoría	|
|	CU_PRESTASHOP_ADMIN_034	|	Eliminar atributo	|	Catálogo	|	Eliminar un atributo de una categoría	|
|	CU_PRESTASHOP_ADMIN_035	|	Crear atributo 	|	Catálogo	|	Crear un atributo a una categoría	|
|	CU_PRESTASHOP_ADMIN_036	|	Actualizar atributo	|	Catálogo	|	Actualizar un atributo de una categoría	|
|	CU_PRESTASHOP_ADMIN_037	|	Ver detalle característica	|	Catálogo	|	Ver el detalle de una característica de una categoría	|
|	CU_PRESTASHOP_ADMIN_038	|	Eliminar característica	|	Catálogo	|	Eliminar una característica de una categoría	|
|	CU_PRESTASHOP_ADMIN_039	|	Crear característica 	|	Catálogo	|	Crear una característica a una categoría	|
|	CU_PRESTASHOP_ADMIN_040	|	Actualizar característica	|	Catálogo	|	Actualizar una característica de una categoría	|
|	CU_PRESTASHOP_ADMIN_041	|	Agregar proveedor	|	Catálogo	|	Crear un nuevo proveedor	|
|	CU_PRESTASHOP_ADMIN_042	|	Actualizar proveedor	|	Catálogo	|	Actualizar información de un proveedor seleccionado	|
|	CU_PRESTASHOP_ADMIN_043	|	Listar proveedores	|	Catálogo	|	Consulta de los proveedores existentes del Marketplace	|
|	CU_PRESTASHOP_ADMIN_044	|	Ver detalle proveedor	|	Catálogo	|	Ver detalle de un proveedor	|
|	CU_PRESTASHOP_ADMIN_045	|	Eliminar proveedor	|	Catálogo	|	Eliminar un proveedor seleccionado	|
|	CU_PRESTASHOP_ADMIN_046	|	Agregar una marca	|	Catálogo	|	Crear una nueva marca de productos	|
|	CU_PRESTASHOP_ADMIN_047	|	Actualizar una marca	|	Catálogo	|	Actualizar información de una marca de productos seleccionada	|
|	CU_PRESTASHOP_ADMIN_048	|	Listar proveedores	|	Catálogo	|	Consulta de las marcas existentes en el Marketplace	|
|	CU_PRESTASHOP_ADMIN_049	|	Ver detalle proveedor	|	Catálogo	|	Ver detalle de una marca seleccionada	|
|	CU_PRESTASHOP_ADMIN_050	|	Eliminar marca	|	Catálogo	|	Eliminar una marca seleccionada	|
|	CU_PRESTASHOP_ADMIN_051	|	Agregar dirección de una marca	|	Catálogo	|	Crear ubicación (dirección, lugar, código postal.) de una marca	|
|	CU_PRESTASHOP_ADMIN_052	|	Actualizar dirección de una marca	|	Catálogo	|	Actualizar ubicación (dirección, lugar, código postal.)  de una marca.	|
|	CU_PRESTASHOP_ADMIN_053	|	Listar direcciones de las marcas existentes en el Marketplace	|	Catálogo	|	Consulta de las direcciones de marcas existentes en el Marketplace	|
|	CU_PRESTASHOP_ADMIN_054	|	Eliminar dirección marca	|	Catálogo	|	Eliminar dirección de una marca seleccionada	|
|	CU_PRESTASHOP_ADMIN_055	|	Crear archivo	|	Catálogo	|	Se registra información y se adjunta archivo digitalizado	|
|	CU_PRESTASHOP_ADMIN_056	|	Modificar archivo	|	Catálogo	|	Se modifica la información del archivo y da la opción de cambiar el adjunto	|
|	CU_PRESTASHOP_ADMIN_057	|	Eliminar archivo	|	Catálogo	|	Permite eliminar un archivo seleccionado (tanto información como adjunto)	|
|	CU_PRESTASHOP_ADMIN_058	|	Lista stock de productos	|	Catálogo	|	Visualiza el stock de los productos existentes en el Marketplace. 	|
|	CU_PRESTASHOP_ADMIN_059	|	Actualizar stock de un producto	|	Catálogo	|	Permite actualizar el stock de los productos	|
|	CU_PRESTASHOP_ADMIN_060	|	Listar clientes del Marketplace	|	Clientes	|	Muestra el listado de clientes existentes en el Marketplace	|
|	CU_PRESTASHOP_ADMIN_061	|	Añadir un nuevo cliente en el Marketplace	|	Clientes	|	Crea un nuevo cliente	|
|	CU_PRESTASHOP_ADMIN_062	|	Modificar información cliente en el Marketplace	|	Clientes	|	Permite modificar los datos de un cliente.	|
|	CU_PRESTASHOP_ADMIN_063	|	Eliminar clientes seleccionados	|	Clientes	|	Permite eliminar un listado de clientes seleccionados	|
|	CU_PRESTASHOP_ADMIN_064	|	Ver detalle cliente	|	Clientes	|	Ver detalle de un cliente seleccionado	|
|	CU_PRESTASHOP_ADMIN_065	|	Eliminar cliente	|	Clientes	|	Permite eliminar un cliente seleccionado	|
|	CU_PRESTASHOP_ADMIN_066	|	Activar cliente	|	Clientes	|	Cambia el estado del cliente a activo	|
|	CU_PRESTASHOP_ADMIN_067	|	Inactivar cliente	|	Clientes	|	Cambia el estado del cliente a inactivo	|
|	CU_PRESTASHOP_ADMIN_068	|	Activar listado de clientes	|	Clientes	|	Cambia el estado de un listado de clientes a inactivo	|
|	CU_PRESTASHOP_ADMIN_069	|	Inactivar listado de clientes	|	Clientes	|	Cambia el estado de un listado de clientes a inactivo	|
|	CU_PRESTASHOP_ADMIN_070	|	Agregar dirección de un cliente	|	Clientes	|	Crear ubicación (dirección, lugar, código postal.) de un cliente	|
|	CU_PRESTASHOP_ADMIN_071	|	Actualizar dirección de un cliente	|	Clientes	|	Actualizar ubicación (dirección, lugar, código postal.)  de un cliente	|
|	CU_PRESTASHOP_ADMIN_072	|	Listar direcciones de los clientes existentes en el Marketplace	|	Clientes	|	Consulta de las direcciones de clientes existentes en el Marketplace	|
|	CU_PRESTASHOP_ADMIN_073	|	Eliminar dirección cliente	|	Clientes	|	Eliminar dirección de un cliente seleccionado	|
|	CU_PRESTASHOP_ADMIN_074	|	listar mensajes de pedido existentes	|	Servicio al cliente	|	Muestra el listado de mensajes de pedido	|
|	CU_PRESTASHOP_ADMIN_075	|	Crear un mensaje de pedido	|	Servicio al cliente	|	Permite configurar un nuevo mensaje de pedido	|
|	CU_PRESTASHOP_ADMIN_076	|	Modificar un mensaje de pedido	|	Servicio al cliente	|	Permite modificar un nuevo mensaje de pedido	|
|	CU_PRESTASHOP_ADMIN_077	|	Eliminar un mensaje de pedido	|	Servicio al cliente	|	Permite modificar un nuevo mensaje de pedido	|
|	CU_PRESTASHOP_ADMIN_078	|	Listar devoluciones	|	Servicio al cliente	|	Muestra el listado de devoluciones generadas en el Marketplace	|
|	CU_PRESTASHOP_ADMIN_079	|	Configurar devolución	|	Servicio al cliente	|	Permite configurar el manejo de devoluciones en el Marketplace.	|