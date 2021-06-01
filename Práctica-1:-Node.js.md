# Good Vibes Clothing

***

## Back-end


Se trata de un servidor web creado utilizando nodejs, este servidor es capaz de proporcionar correctamente archivos html, css, javascript e imágenes, y en caso que se solicite un archivo no existente, devuelve una página html de error.

Consta de un único fichero llamado `tienda.js`.

En este fichero se encuentran los módulos _http, fs y url._

El manejo de las peticiones y respuestas, se realiza mediante un servidor (funcionando en local en el puerto 9000) que a partir de la url de la petición, identifica el recurso solicitado y lo busca en el path adecuado para cada recurso y lo devuelve con una respuesta 200 Ok.

En el caso en el que el recurso solicitado no existiese o se encontrase en otro path, el servidor devuelve una respuesta 404 Not Found.

## Front-end

Está formada por un conjunto de páginas html y css, las cuales son: página principal, página de cada producto y página de error de solicitud, y un fichero css para el diseño de todas las páginas.

## Puesta en marcha

Para iniciar el servidor, debemos ejecutar el comando: `node tienda.js` desde el terminal y en el directorio en el cual se encuentre el fichero.

A continuación, desde un navegador web, como por ejemplo _Firefox_ accedemos a la dirección `localhost:900`.

# Licencia
![](https://upload.wikimedia.org/wikipedia/commons/2/2f/CC_BY-SA_3.0.png)
  