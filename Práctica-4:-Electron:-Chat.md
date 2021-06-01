# **Good Vibes | Chat**

***

## Funcionamiento y Puesta en Marcha.

Para el funcionamiento de nuetro chat, debemos instalar las dependecias con el comando `npm i [paquete]`
* websocket
* colors
* express
* socket.io
* electron

En esta práctica el fichero `main.js` es una continuación del fichero servidor que haciamos uso en la P3, este se encarga además, gracias a _Electron_, de cargar las dependencias y de crear el entorno gráfico e intercambiar datos entre el mismo y el servidor.

Una vez instalado todos las dependencias en el directorio, iniciamos el servidor desde terminal con el comando `npm start`.

Una interfaz se cargará mostrándonos información relativa al sistema, usuarios conectados, muestra la ip a la que debe conectarse un dispositivo para poder unirse al chat y un display donde se hará el registro de todas las interacciones de los diferentes usuarios con el chat. 
Además cuenta con un botón que enviará un mensaje de prueba a cada uno de los usuarios conectados.

Para acceder al chat como usuario, seguimos el mismo proceso que en la P3, desde un navegador buscamos la url `localhost:9000` y nos registramos con un _nick_ y empezamos a chatear.


# Licencia
![](https://upload.wikimedia.org/wikipedia/commons/2/2f/CC_BY-SA_3.0.png)
  