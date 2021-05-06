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
Por defecto, al acceder al recurso principal de mi página web se obtiene el fichero index.html, ubicado en la carpeta *public*. Tras pulsar el enlace de acceso al chat seremos dirigidos a la página *chat.html* cuyo fichero es el encargado de lanzar el cliente Javascript y proporcionarnos todas las funcionalidades que tenemos como clientes. El script del cliente se encarga de obtener las posiciones de memoria donde se encuantran el display de los mensajes y el cuadro de texto para escribir mensajes, de esa forma podrá modificarlo y tratar su contenido.

En este momento se inicia la comunicación mediante **WebSockets** entre el cliente y el servidor, accediendo al evento 'connect'. Cuando accedemos a dicho evento, se añade un usuario más a la variable que almacena **el número de usuarios**. A su vez, nos saltará un cuadro emergente, lanzado mediante la función *prompt* desde el cliente, pidiendo un nick que se almacenará en una variable para luego imprimirlo por pantalla junto a los mensajes que se vayan enviando. Hay dos intentos para introducir el nick en caso de que el primer intento sea cancelado. Una vez introducido el nick, éste se enviará al servidor mediante el evento *nick*, el servidor lo almacenará en una array junto con los demás nicks de los clientes, de esta manera ya tenemos disponible toda la información de nuestro cliente en el servidor y podemos escribir el mensaje correspondiente a que el usuario con el nick x se ha conectado.

Ahora el servidor se queda esperando a recibir uno de los dos siguientes eventos: 

1. Evento *disconnect*: cuando el usuario cierra la pestaña del navegador en la que está utilizando el chat, el servidor reduce en 1 la variable que almacena el número total de usuarios, envia un mensaje informativo de que dicho usuario ha abandonado el chat y elimina su nick correspondiente del array de nicks. Para eliminar el nick correspondiente y no otro, lo que se hace es buscar **la posición** que ocupaba dicho nick en su array (mediante la función *indexOf()*) y tras ello utiliza la función *splice()* sobre el array pasándole como argumento la posición obtenida anteriormente y un '1' indicando que se quiere borrar un elemento.

2. Evento *message*: este evento se desarrolla entre el cliente y el servidor y lo he dividido en dos casos (*cmd* y *msg*). Lo primero que ocurre cuando nosotros escribimos un mensaje en el cuadro de texto es que en el cliente tenemos una función que analiza dicho mensaje para clasificarlo según su contenido. El mensaje puede caer en uno de los siguientes tres casos:

   * El mensaje era concretamente "/clear": no enviamos nada al servidor, directamente vaciamos el chat puesto que es la acción que nos han pedido.
   
   * El mensaje empezaba por el caracter '/' pero no es "/clear": el cliente ha escrito un comando, envío el evento *cmd* al servidor. Ahora, el servidor comprueba mediante un switch-case cuál ha sido el comando enviado por el cliente de entre todos los comandos que tiene disponibles. Obtiene el mensaje de respuesta correspondiente a dicho comando y se lo envía a la aplicación de ese cliente en concreto. La aplicación del cliente será la encargada de imprimir el mensaje por pantalla junto con el sonido correspondiente a la llegada de un mensaje. En caso de que el cliente haya escrito un comando inexistente en el servidor, se le enviará un mensaje notificándole de ello. El mensaje de respuesta a los comandos será representado en el display con color **rojo**.

   * El mensaje no se clasifica en ninguno de los casos anteriores: el cliente ha escrito un mensaje destinado a todos los cliente del chat, por ello se emite con el evento *msg*. Cuando al servidor le llega un mensaje emitido mediante este evento, se encarga de componer otro mensaje en el que aparece el nick del usuario correspondiente precediendo al mensaje recibido. Tras ello, envía el mensaje completo a todos los clientes conectados, cuyas aplicaciones serán las encargadas de representarlo por pantalla junto con el sonido característico. Los mensajes enviados por los clientes serán representados en el display con color **azul**.
