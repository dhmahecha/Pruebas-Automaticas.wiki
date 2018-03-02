## DISEÑO DE LA HERRAMIENTA DE AUTOMATIZACIÓN DE PRUEBAS
### 1. Definición de actores

![actores](https://user-images.githubusercontent.com/21015154/36500250-c66dc9cc-1711-11e8-8506-bb9259f94797.jpg)

| Actor | Descripción |
| ------------- |-------------| 
|Tester|Usuario encargado de ejecutar las pruebas de una de las aplicaciones seleccionadas|
|Gestor de Reportes|Es el encargado de la generación de reportes con base a los resultados obtenidos en la ejecución de las pruebas|

### 2. Definición de casos de uso iniciales.

![casos de uso](https://user-images.githubusercontent.com/21015154/36500269-de34f120-1711-11e8-80fc-937be4733f32.jpg)

| Caso de uso | Descripción |
| ------------- |-------------| 
|Instalar software pruebas|soporta la instalación del software necesario para la ejecución de pruebas automáticas, requiere del gestor de instalación npm|
|Configurar prueba|Permite la configuración de las pruebas que serán ejecutadas|
|Ejecutar prueba|Lanza la ejecución de las pruebas automáticas|
|Generar reporte|Con base al resultado de ejecución de las pruebas se deben presentar reportes de manera amigable para el usuario |

### 3. Diagrama de contexto de la aplicación
![contexto](https://user-images.githubusercontent.com/21015154/36503193-3e7adaa6-171a-11e8-9a46-f889a45c3521.png)

### 4. Diseño del diagrama de componentes.

![diagrama de componentes](https://user-images.githubusercontent.com/21015154/36500303-f2dae0c6-1711-11e8-82e3-c1cfbe4f4e46.jpg)

### 5. Modelo de Datos.

![modelo de datos](https://user-images.githubusercontent.com/21015154/36879761-48511d0e-1d93-11e8-9c61-d6f2d67712e8.jpg)

### 6. Identificación de los requerimientos técnicos para la ejecución de las aplicación de pruebas.

Las herramientas que se requieren para el entorno de desarrollo, instalación y ejecución  de la aplicación diseñada son:

### - Instalación

![npm](https://user-images.githubusercontent.com/21015154/36505646-30e88bc4-1722-11e8-9548-786b14c01a22.png)

Manejador de paquetes por defecto para Node.js, un entorno de ejecución para JavaScript.

### - Entorno de ejecución

![nodejs](https://user-images.githubusercontent.com/21015154/36507110-b4ffdb52-1726-11e8-8889-eba13b3cad16.png)

Entorno en tiempo de ejecución multiplataforma, de código abierto, para la capa del servidor

### - Almacenamiento

![descarga](https://user-images.githubusercontent.com/21015154/36505709-55312e64-1722-11e8-9d6e-db37ff490aa9.png)

Se usará una base de datos no relacional mongoDB que favorecerá la escalabilidad de la aplicación

### - Solución de pruebas E2E

![images](https://user-images.githubusercontent.com/21015154/36505952-25396ca2-1723-11e8-8f51-0fba66f330af.png)
 Herramienta basada en JavaScript, con una sintaxis familiar y se ejecuta bajo NodeJs 

![banner](https://user-images.githubusercontent.com/21015154/36505663-38bcc180-1722-11e8-81ed-a26c4ab1c381.jpg)
Se escriben pruebas de una manera muy sencilla y rápida, sintaxis muy intuitiva.

### - Auditoria

![ligthouse](https://user-images.githubusercontent.com/21015154/36505943-1e899d0a-1723-11e8-8ed0-9de309e4a43f.jpeg)
Lighthouse es una herramienta automatizada de código abierto diseñada para mejorar la calidad de tus apps web

### - Infraestructura requerida

Nos soportaremos en AWS para contar con una infraestructura en la nube que permita la ejecución tanto de la aplicación a probar como la ejecución de pruebas de una manera escalable.

![aws-logo](https://user-images.githubusercontent.com/21015154/36505724-6063cea4-1722-11e8-884e-879d3c03d590.png)

Se requerira de:

- Nodos EC2 para la instalación de la aplicación de pruebas y para las aplicaciones que serán probadas.
- Balanceador de carga: que permitan el escalamiento del modulo de ejecución
- Cola: Que se enecargara de encolar las peticiones de procesamiento y distribuirlas en los diferentes nodos de ejecución.
- Servidor NFS: Para almacenar los resultados multimedia y logs logrados en la ejecución de las pruebas.


