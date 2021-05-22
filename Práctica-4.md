# Práctica 4: Aplicación Web de Chat con Electron

Esta cuarta práctica consiste crear un proyecto con **Node js** consistente en añadir funcionalidades de **Electron** a nuestra **aplicación Web de Chat** de la práctica 3. De esta forma cualquier usuario pueda descargarla y usarla en su ordenador, llegando a usarla desde un archivo ejecutable de Linux o incluso en sus dispositivos móviles al escanear un código QR. 

La aplicación dispondrá de una *interfaz gráfica* donde se muestra información acerca del sistema donde se ejecute, información del chat como los mensajes recibidos o el número de usuario y también la URL y código QR correspondientes para unirse al chat.

Una característica a destacar es que **no se ha hecho ningún cambio sobre el código del chat programado anteriormente**. Todos las adiciones son para crear y dejar totalmente funcional la interfaz gráfica de Electron.

Ahora, al tratarse de un **proyecto**, los ficheros que debe incluir son los siguientes:

* Ficheros fuente: *main.js*, *frontpage.js*, *frontpage.css*, *frontpage.html* y toda la carpeta *public* de la práctica anterior.

* Dependencias externas: están dentro de la carpeta *node_modules*, que no he subido al repositorio

* Información sobre el proyecto: toda la información está incluida en los ficheros *package.json* y *package-lock.json*, que describen el árbol de dependencias de mi programa. También incluyen la información necesaria para iniciar el programa.

Es muy sencillo arrancar la aplicación desde cualquier ordenador que tenga Node js instalado. Los pasos a seguir son los siguientes:

1. Descargar el repositorio en nuestro disco local y abrir una ventana del terminal, entrando en la carpeta del proyecto.

2. Ejecutar los siguientes comandos en orden en la consola:

> npm install

De esta manera se habrán descargado las dependencias necesarias para que funcione la aplicación.

> npm start

Al lanzar este segundo comando, node leerá del fichero *package.json* el comando para lanzar nuestro programa y lo ejecutará. 

Una vez ejecutado saltará en la pantalla una ventana de *Electron*, que en realidad es un navegador, con la que podremos monitorizar la aplicación y usar la **Url** o **código QR** que contiene para acceder a la página del chat como en la práctica 3.