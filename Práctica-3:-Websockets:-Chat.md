# **Good Vibes | Chat**

***
## Funcionamieno y Puesta en marcha.

El chat se basa en el uso de _websocket_, y las librerías _express_ y _socket.io_.

Para iniciar el chat, debemos ejecutar desde el terminal, en el directorio de la práctica P3: `server.js`.

A continuación el servidor se iniciará y estará escuchando en el puerto `9000`, desde una o varias pestañas del navegador, tantas como usuarios queramos, accederemos a la interfaz web del chat, buscando la url: `localhost:9000`.

La primera parte de chat, nos indica que utilicemos un _nick_ para poder acceder al mismo, este _nick_ debe ser único, es decir, en caso que haya un usuario conectado usandolo, se le denegará el acceso y deberá usar un _nick_ distinto.

Una vez dentro, ya podremos chatear con los usuarios conectados, el servidor se encargará de identificar cada tipo de mensaje (evento), tanto de conexión, desconexión, mensaje o ayuda.

En el caso de un mensaje de ayuda `/help`, el servdidor mostrará al usuario solicitante los distintos comandos disponibles, y una breve descripción de cada uno.

# Licencia
![](https://upload.wikimedia.org/wikipedia/commons/2/2f/CC_BY-SA_3.0.png)
  
