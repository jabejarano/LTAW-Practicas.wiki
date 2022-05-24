## Práctica 1

![](https://github.com/jabejarano/LTAW-Practicas/blob/main/P0/wiki/Presentación%20de%20Finanzas%20Informe%20Finanzas%20Patrones%20Abstractos%20Minimalista%20Negro%20Blanco%20y%20Verde%20Azulado.png)

### ÍNDICE 
* [Documentación Ténica](https://github.com/jabejarano/LTAW-Practicas/wiki/Práctica-1:-TIENDA#Documentación-Técnica)
  * [Servidor Web (back end)](https://github.com/jabejarano/LTAW-Practicas/wiki/Práctica-1:-TIENDA#servidor-web-back-end)
  * [Front End](https://github.com/jabejarano/LTAW-Practicas/wiki/Práctica-1:-TIENDA#Front-End)
* [Mejoras](https://github.com/jabejarano/LTAW-Practicas/wiki/Práctica-1:-TIENDA#Mejoras)
* [Manual de Usuario](https://github.com/jabejarano/LTAW-Practicas/wiki/Práctica-1:-TIENDA#Manual-de-Usuario)
* [Autor](https://github.com/jabejarano/LTAW-Practicas/wiki/Práctica-1:-TIENDA#autor)
* [Licencia](https://github.com/jabejarano/LTAW-Practicas/wiki/Práctica-1:-TIENDA#licencia)

## Documentación Técnica
### Servidor web (back end)
El servidor lo he implementado utilizando node.js, usando los módulos url, fs y http. El servidor (tienda.js) junto con todos los archivos html y css que he necesitado para realizar esta práctica está en la carpeta P1. También junto con estos archivos está la carpeta "imagenes" donde están las imagenes que he utlizado para completar la práctica. El servidor escucha en el puerto 9090. El servidor ha sido creado con createServer en función de retro llamada. En el caso de que se solicite algún recurso no disponible genera una página de error (tienda_error.html, tienda_error.css).

### Front End
La tienda está hecha con páginas estáticas tanto en HTML como en css. La página principal consta de dos archivos (tienda.html y tienda.css) en los cuales están la organización y el diseño de la página. En la página principal nos vamos a encontrar con el título de la tienda y nos ofrece 3 géneros distintos de cine, podremos hacer click en el que queramos y nos dirigirá a la página de cada uno, además, de la licencia. En el caso de hacer click en uno de los géneros la página solicitará el archivo html del mismo (terror.html, accion.html y cienciaficcion.html) en este caso TODOS comparten el mismo archivo css (pelis.css) en este archivo están el diseño de las distintas páginas de las películas. Desde la página de cada artículo podemos volver a la página principal pulsando el botón "página principal"
## Mejoras
No he implementado mejoras
## Manual de usuario. 
Bienvenido/a a la mejor página de películas.

El funcionamiento de esta página es muy simple:

En primer lugar nada más entrar nos encontraremos con el nombre de la tienda **"BLOCKBUSTERS"** y más abajo 3 géneros de cine, si haces click en cualquiera de los 3 entraras en la página de la película de ese género (corre!! cada mes cambian las películas que hay en oferta). En cada página de cada película encontrarás el nombre de la Peli junto con su portada, una ficha técnica y una breve sinopsis de la misma. Dentro de cada página podrás volver a la página principal pulsando sobre el botón "Página principal". 

## Autor
[José Antonio Bejarano Sigüenza](https://github.com/jabejarano)
## Licencia
![](https://github.com/jabejarano/LTAW-Practicas/raw/main/P0/wiki/Captura%20de%20pantalla%202022-02-07%20a%20las%2013.19.26.png)