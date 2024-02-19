# Node + Express wiki
## ¿Qué és Node y Express?
### Node

#### ¿Qué es Node?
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

#### ¿Qué es Express?
Express.js es como un kit de construcción minimalista para construir el backend de tu sitio web. En lugar de empezar desde cero, Express.js te proporciona todas las herramientas básicas que necesitas para crear un backend sólido. Además piensa en Express.js como un mapa que te muestra cómo llegar a diferentes partes de tu sitio web. 

Con Express.js, puedes definir fácilmente qué sucede cuando alguien visita diferentes URLs en tu sitio, como qué página ven o qué datos obtienen. No contento con eso es como un conjunto de bloques de construcción LEGO. Puedes agregar fácilmente nuevas características y funcionalidades a tu backend utilizando componentes adicionales (llamados middleware) que se conectan sin problemas.

Proporciona una herramienta de interfaz de línea de comandos Node Package Manager (NPM), donde los desarrolladores pueden obtener paquetes desarrollados. También obliga a los desarrolladores a seguir el principio de No te repitas (DRY).
 El principio DRY pretende reducir la repetición de patrones de software, sustituyéndolos por abstracciones, o utilizando normalizaciones de datos para evitar la redundancia. 