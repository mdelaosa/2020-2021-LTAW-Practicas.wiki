![Práctica 3](https://github.com/mdelaosa/2020-2021-LTAW-Practicas/blob/main/P3/Wiki/titulo3-wiki.png?raw=true)

## Índice
+ [Descripción](#Descripci%C3%B3n)
    + [Mejoras](#Mejoras)
+ [Visual](#Visual)
+ [Licencia](#Licencia)
+ [Créditos](#cr%C3%A9ditos)


# Documentación 
![](https://github.com/mdelaosa/2020-2021-LTAW-Practicas/blob/main/P3/Wiki/titulo1.png?raw=true)
## Descripción
En esta práctica se ha realizado, de una manera sencilla, un chat que tiene tanto back-end como front-end. En primer lugar, es necesario que visites [este link](https://github.com/mdelaosa/2020-2021-LTAW-Practicas/tree/main/P3) en el que se encuentran todos los archivos para visualizar este proyecto. La carpeta S8 puede ser obviada, ya que lo importante está en la carpeta llamada public y en el archivo que se encuentran directamente en el [link](https://github.com/mdelaosa/2020-2021-LTAW-Practicas/tree/main/P3).

Para la realización del chat, *El Chat del Pueblo*, lugar en el que se comenta la información ocurrida en Marbella (Vice) se ha programado en Javascript, HTML y CSS.

Es necesario descargar los archivos que se encuentran en la carpeta P3, sin ser necesario descargar el resto de carpetas internas, a excepción de la llamada "public", que si habrá que descargarla. Después, habrá que lanzar el servidor mediante el comando **node tienda.js**, que escucha de manera predefinida en el puerto **9000**, para ver lo que ocurre, será necesario poner en el navegador **http://localhost:9000/index.html**. En el caso de que se pruebe con **http://localhost:9000/** aparecerá un link que permitirá acceder al chat.

El proyecto tiene las imágenes de manera online, el único archivo que toma en local es el audio que suena cuando se envía un mensaje.

### Mejoras
La mejora implementada ha sido que cuando se envía un mensaje, ya sea con el botón de enviar o pulsando el botón de intro, sonará un pequeño sonido gracias a la función `audio.play()` que se encuentra en chat-server.js, además se ha conseguido que el chat indique cuándo escribe un usuario solo por primera vez.
Respecto al front-end se ha implementado una mejora en las barras de scroll, que es apreciable desde el navegador de Chrome, así como el resto de visuales.

## Visual
A continuación se muestra con un gif el funcionamiento de esta práctica.

![](https://github.com/mdelaosa/2020-2021-LTAW-Practicas/blob/main/P3/Wiki/gif_funcionamiento_chat.gif?raw=true)

Los comandos que se pueden ver en el chat se muestran como aparece en el siguiente gif.

![](https://github.com/mdelaosa/2020-2021-LTAW-Practicas/blob/main/P3/Wiki/gif_comandos.gif?raw=true)

Si hubiera algún fallo en la carga de la página, solo será necesario hacer f5

### Licencia

| Imágenes de títulos | Resto documentación |
|---------|-------|
| ![](https://github.com/mdelaosa/2020-2021-LTAW-Practicas/blob/main/P0/Wiki/c.png?raw=true) Todos los derechos reservados |   ![](https://github.com/mdelaosa/2020-2021-LTAW-Practicas/blob/main/P0/Wiki/cc.png?raw=true) Creative Commons by SA  |



### Créditos
+ [Obijuan](https://github.com/myTeachingURJC/2020-2021-LTAW-Practicas)
+ [mdelaosa](https://github.com/mdelaosa)