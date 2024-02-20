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
![](https://miro.medium.com/v2/resize:fit:786/format:webp/1*kMNzu4zx40QvwQUWa9dCOw.png)

Express.js es como un conjunto de herramientas que te facilita construir la parte trasera (backend) de tu sitio web. En lugar de empezar desde cero y tener que construir cada parte, Express.js te proporciona todo lo básico que necesitas para hacer un backend sólido.

Imagina que tu sitio web es como una casa. Express.js te da las herramientas básicas para construir esa casa, como las paredes, el techo y las puertas. Pero también te da un mapa que te muestra cómo llegar a diferentes partes de tu casa. Puedes decirle a Express.js qué hacer cuando alguien visite diferentes partes de tu sitio web, como qué página ver o qué información mostrar.

Además, Express.js es como un juego de bloques de construcción LEGO. Puedes añadir fácilmente nuevas características y funcionalidades a tu sitio web utilizando piezas adicionales (llamadas middleware) que se encajan perfectamente con Express.js.

Por último, Express.js te ofrece herramientas adicionales como una interfaz de línea de comandos y el principio DRY. El principio DRY te ayuda a escribir código de manera más eficiente, evitando la repetición innecesaria y haciendo que tu código sea más fácil de mantener y entender.

#### Instalación
Debemos crear una carpeta donde haremos nuestro proyecto e instalaremos los paquetes, ya que express no es un programa en si sino como una extensión.
```
**mkdir <nombre de la carpeta>**
**cd <nombre de la carpeta>**

**npm install express --save**
```

## Como crear un servicio web en Node y Express (NPM)

### ¿Qué es el NPM?
NPM es el ecosistema de paquetes de Node.js. Es el mayor ecosistema de todas las bibliotecas de código abierto del mundo, con más de un millón de paquetes y creciendo. El uso de NPM es gratuito y miles de desarrolladores de código abierto contribuyen a él diariamente. Puedes gestionar las versiones de tus paquetes, revisar las dependencias e incluso configurar scripts personalizados en tus proyectos a través de esta utilidad de línea de comandos. 

Uno de los NPM más populares es **Express** por lo que en la sección anterior hemos descargado ya un NPM, pero daré unos tips para complementar la instalación. Se puede especificar la bandera -g (global) si desea instalar un paquete en el contexto global. Esto te permite utilizar el paquete en cualquier lugar de tu máquina.  

Cuando se inicializa una nueva aplicación, NPM crea automáticamente un archivo package.json que consiste en todos los paquetes NPM. Es aquí donde puedes especificar versiones, dependencias y scripts personalizados. Hay una larga lista de comandos que vienen con la utilidad NPM, incluyendo _**publish**_, _**audit**_, _**run**_, y más. Puedes comprobar cómo usarlos usando el comando _**npm help**_.


## Como funciona las rutas y crear un servidor

### ¿Qué es un servidor?
Un servidor es responsable de tomar las solicitudes de los clientes a través de su software, realizando el conjunto de tareas requeridas, y finalmente enviando las respuestas a los clientes. Express es un framework que nos ayudará a crear un servidor en Node.

### Ejemplo Hola mundo 
Abre tu editor de texto e introduce este código:

```
// holaMundo.js
const express = require('express')
const app = express() // initialize app
const port = 3000

// GET callback function returns a response message
app.get('/', (req, res) => {
res.send('Hello World! Welcome to Node.js')
})


app.listen(port, () => {
console.log(`Server listening at http://localhost:${port}`)
})
```
A continuación, ejecutaremos nuestro servidor con el siguiente comando.
```
_**node <nombre_del_archivo>.js**_

```
### Explicación
Esta parte es la inicialización creamos una variable que le decimos que NPM requiere y es el que estamos utilizando en este caso express, inicializamos la app de express y creamos otra variable que será el puerto donde se abrirá la aplicación. 
```
const express = require('express')
const app = express() // inicialización de la app
const port = 3000
```

Este pequeño código habla de que en la constante donde hemos inicializado la app le decimos que estamos utilizando el método get para mostrar datos en la ruta _/_ aunque podemos especificar cualquier ruta. El req es una variable interna que contiene cualquier dato que ha recogido de la parte cliente y el res es la respuesta que queremos enviar a la pregunta del req. En este caso solo queremos enviar una respuesta que es el mensaje _Hello World! Welcome to Node.js _  
```
app.get('/', (req, res) => {
res.send('Hello World! Welcome to Node.js')
})
```

Por último pero no menos importante tenemos el este párrafo de código que en la variable app le decimos que escuche el puerto que hemos especificado arriba en este caso el 300 y lo mostramos en consola para que ha nosotros sea fácil de abrir. 
```
app.listen(port, () => {
console.log(`Server listening at http://localhost:${port}`)
})
```