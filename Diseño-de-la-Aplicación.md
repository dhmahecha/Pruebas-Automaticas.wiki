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


### 5. Identificación de los requerimientos técnicos para la ejecución de las herramientas de pruebas.

Las herramientas que se requieren para la ejecución de la herramienta diseñada son:


Se contará con una infraestructura en la nube 