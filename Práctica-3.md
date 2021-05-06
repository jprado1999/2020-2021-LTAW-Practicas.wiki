# Práctica 3: Aplicación Web de Chat utilizando Websockets

Esta tercera práctica consiste en implementar una **aplicación Web de Chat**, en el que múltiples usuarios puedan hablar entre sí a través del **Navegador**. La aplicación consiste en un programa servidor hecho en **node.js**, al que se pueden conectar los clientes utilizando distintos navegadores, e incluso desde el navegador de un teléfono móvil.

En esta práctica, aparte de las especificaciones mínimas, he implementado las siguientes mejoras: **la reproducción de sonidos cuando se reciben mensajes o entra alguien al chat**, la posibilidad de **utilizar un nick para identificar a los usuarios** y **mostrar dichos nicks cuando se pide la lista de usuarios conectados**.

Para ejecutar el servidor, basta con escribir en un terminal dentro de la carpeta P3 del directorio:

> node server.js

Posteriormente hay que entrar en el navegador web que se prefiera y poner la dirección:

> 127.0.0.1:8080

En el momento que se escriba esta dirección, el usuario verá una **antesala** al *Cyber-Chat* en su navegador, de esta forma se controla la entrada de los usuarios al mismo. Tras pulsar el único enlace que se muestra en pantalla se accede al *Cyber-Chat*. Ahora nos saltará un cuadro emergente pidiendo un nick con el que identificarnos, podemos escribir el nick que deseemos o darle a cancelar. Si cancelamos dicha acción se nos volverá a pedir un nick puesto que le hemos podido dar a cancelar por error. Si en esta segunda oportunidad no introducimos un nick, el chat nos identificará con un nick *null*, es decir, sin valor, lo que provocará que aparezca un espacio en blanco en nuestra posición del array de clientes.

Tanto si hemos escrito un nick como si no, entraremos al *Cyber-Chat* y podremos chatear libremente con toda la gente que esté conectada. Para enviar un mensaje es tan simple como escribirlo en el cuadro de texto que aparece en la parte inferior de la pantalla, donde pone "Escribe aquí los mensajes...". Para enviar el mensaje que hemos escrito simplemente hay que pulsar la tecla **Enter** del teclado o su correspondiente versión en los teclados del teléfono móvil.

Una lista de comandos útiles para los usuarios son: 

* /help: Mostrará una lista con todos los comandos soportados
* /list: Devolverá el número de usuarios conectados y sus nicks
* /hello: El servidor nos devolverá el saludo
* /date: Nos devolverá la fecha y hora actuales
* /clear: Vacía el chat

En el propio chat podremos ver un **display** donde irán apareciendo todos los mensajes de los usuarios, que se mostrarán indicando primero el **nick** del usuario que escribe el mensaje y tras ello el **propio mensaje**,de la siguiente forma: 

> Pepe: Hola buenas tardes

Para salir del *Cyber-Chat* hay que cerrar la pestaña del navegador que estemos utilizando para ello.

## Documentación técnica del Chat

Para crear este chat he utilizado el módulo **express** de Javascript, un servidor como el utilizado en las prácticas anteriores y a todo ello le he añadido las funcionalidades de la biblioteca socket.io para la comunicación entre cliente y servidor mediante **WebSockets**.
Por defecto, al acceder al recurso principal de mi página web se obtiene el fichero index.html, ubicado en la carpeta *public*. Tras pulsar el enlace de acceso al chat seremos dirigidos a la página *chat.html* cuyo fichero es el encargado de lanzar el cliente Javascript y proporcionarnos todas las funcionalidades que tenemos como clientes.

Nada más entrar nos saltará un cuadro emergente, lanzado mediante la función *prompt* desde el cliente, pidiendo un nick que se almacenará en una variable para luego imprimirlo por pantalla junto a los mensajes que se vayan enviando. Hay dos intentos para introducir el nick en caso de que el primer intento sea cancelado. 

En este momento se inicia la comunicación mediante **WebSockets** entre el cliente y el servidor, accediendo al evento 'connect'. Cuando accedemos a dicho evento, se añade un usuario más a la variable que almacena **el número de usuarios**, de esta manera ya tenemos disponible toda la información de nuestro cliente.
 

