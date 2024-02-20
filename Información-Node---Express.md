# Node + Express wiki
## ¿Qué és Node y Express?
### Node

#### ¿Qué es?
Node.js, que es un entorno de ejecución que incluye todo lo necesario para ejecutar un programa escrito en JavaScript. Es un entorno de ejecución de un solo hilo, solo se ejecuta una tarea o proceso a la vez, de código abierto y multiplataforma para crear aplicaciones de red y del lado del servidor rápidas y escalables además es eficiente y adecuada para aplicaciones en tiempo real. 

#### Arquitectura y funcionamiento
![](https://kinsta.com/wp-content/uploads/2021/03/Nodejs-Architecture.png)
Node.js utiliza la arquitectura «Single Threaded Event Loop» para manejar múltiples clientes al mismo tiempo. Echemos un vistazo a cada paso que atraviesa:
  1. **Pool de Hilos Limitado:** Node.js tiene un grupo limitado de empleados (hilos) disponibles para hacer el trabajo.

  2. **Cola de Solicitudes:** Cada vez que llega una solicitud, se coloca en una cola, como una fila en la oficina de correos.

  3. **Bucle de Eventos Principal:** Este es como el jefe de la oficina, siempre está esperando nuevas solicitudes. Cuando llega una solicitud, el jefe 
     la saca de la cola y la examina.

  4. **Procesamiento de Solicitudes:** Si la solicitud es simple y rápida de manejar, el jefe la procesa directamente y envía una respuesta sin ayuda 
     adicional.

  5. **Solicitudes con Operaciones de Bloqueo:** Pero, si la solicitud necesita hacer algo complicado que lleva tiempo (como leer un archivo grande), el 
     jefe no quiere quedarse esperando. Entonces, él llama a uno de los empleados adicionales (un trabajador) del grupo de trabajadores y le asigna la 
     tarea. Mientras tanto, el jefe puede seguir revisando otras solicitudes en la cola.

  6. **Retorno de las Solicitudes Bloqueadas:** Una vez que el trabajador ha terminado su tarea, le informa al jefe, y el jefe pone la solicitud de nuevo 
     en la cola. Esto asegura que el proceso general no se bloquee y que todas las solicitudes sean atendidas.

#### Instalación
Hay diferentes manera de poder instalar la aplicación. 

##### Windows
Descargua el [instalador de Windows](https://nodejs.org/en/#home-downloadhead) directamente desde el sitio web [nodejs.org](https://nodejs.org/).

##### Ubuntu
En Ubuntu 18.04+ puedes instalar Node usando los siguientes comandos.
**sudo apt update**
**sudo apt install nodejs**

### Express

#### ¿Qué es?
![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fmedium.com%2F%40viral_shah%2Fexpress-middlewares-demystified-f0c2c37ea6a1&psig=AOvVaw099SLa22xi4FSUPExrMei6&ust=1708529678087000&source=images&cd=vfe&opi=89978449&ved=0CBAQjRxqFwoTCIC-s5ifuoQDFQAAAAAdAAAAABAY)
Express.js es como un conjunto de herramientas que te facilita construir la parte trasera (backend) de tu sitio web. En lugar de empezar desde cero y tener que construir cada parte, Express.js te proporciona todo lo básico que necesitas para hacer un backend sólido.

Imagina que tu sitio web es como una casa. Express.js te da las herramientas básicas para construir esa casa, como las paredes, el techo y las puertas. Pero también te da un mapa que te muestra cómo llegar a diferentes partes de tu casa. Puedes decirle a Express.js qué hacer cuando alguien visite diferentes partes de tu sitio web, como qué página ver o qué información mostrar.

Además, Express.js es como un juego de bloques de construcción LEGO. Puedes añadir fácilmente nuevas características y funcionalidades a tu sitio web utilizando piezas adicionales (llamadas middleware) que se encajan perfectamente con Express.js.

Por último, Express.js te ofrece herramientas adicionales como una interfaz de línea de comandos y el principio DRY. El principio DRY te ayuda a escribir código de manera más eficiente, evitando la repetición innecesaria y haciendo que tu código sea más fácil de mantener y entender.

#### Instalación
Debemos crear una carpeta donde haremos nuestro proyecto e instalaremos los paquetes, ya que express no es un programa en si sino como una extensión.

**mkdir <nombre de la carpeta>**
**cd <nombre de la carpeta>**

**npm install express@5.0.0-alpha.8 --save**

## Como crear un servicio web en Node y Express



