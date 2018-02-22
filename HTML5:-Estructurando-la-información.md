![](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/raw/master/wiki/html5/Portada/Portada.png)

# Contenido

* [Introducción](#introducci%C3%B3n)
* [Herramientas](#herramientas) 
  * [Editor Atom](#editor-atom)
    * [Arrancando Atom](#arrancando-atom)
    * [Instalando extensiones](#instalando-extensiones)
    * [Abriendo el fichero html "Hola Mundo"](#abriendo-el-fichero-html-hola-mundo)
  * [Visualizando el documento en el navegador](#visualizando-el-documento-en-el-navegador)
* [Nuestro primer documento](#nuestro-primer-documento)
  * [Escribiendo en HTML](#escribiendo-en-html)
  * [Visualizando el HTML en ATOM](#visualizando-el-documento)
  * [Entendiendo las etiquetas](#entendiendo-las-etiquetas)
* [Autor](#autor)
* [Licencia](#licencia)
* [Créditos](#cr%C3%A9ditos)
* [Enlaces](#enlaces)

# Introducción

El [lenguaje HTML](https://es.wikipedia.org/wiki/HTML) es la pieza clave de las **páginas web**. Es un documento de texto plano que nos permite **estructurar** la información. Mostraremos las **herramientas** y daremos las pautas para comenzar a aprender **HTML5**, la última versión estandarizada por el [W3C](https://es.wikipedia.org/wiki/World_Wide_Web_Consortium)

![](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/raw/master/wiki/html5/html5-logo.png)

# Herramientas

Los **documentos HTML** se escriben usando cualquier **editar de texto plano**. Nosotros utilizaremos el editor [Atom](https://atom.io/), que es **libre** y **multiplataforma**. Los ficheros HTML se visualizan utilizando cualquier **navegador**, por ejemplo [Firefox](https://www.mozilla.org/es-ES/firefox/)

## Editor Atom

En los [laboratorios de Linux](https://labs.gsyc.urjc.es/) de la ETSIT de la [Universidad Rey Juan Carlos](http://www.urjc.es/) ya está el Atom **instalado** con algunos **complementos** (*plug-ins*) disponibles. Si estás en otro ordenador, tendrás que instalarlo. Descárgalo desde [esta web](https://atom.io/) y sigue las **instrucciones**

### Arrancando Atom

Este es el **aspecto del escritorio** de los ordenadores del laboratorio cuando todas las aplicaciones está minimizadas. Es un [Ubuntu 16.04.3](https://es.wikipedia.org/wiki/Ubuntu) GNU/Linux

![](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/raw/master/wiki/html5/pant-01.png)

El Atom se **arranca** pinchando en el icono verde de la izquierda, con el dibujo de una especie de átomo

![](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/raw/master/wiki/html5/pant-02.png)

Si es la primera vez que lo abres, te aparecerán **varias pestañas** con información. **Cierralas** todas

![](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/raw/master/wiki/html5/pant-04.png)

En esta **animación** se muestra el proceso de arranque:

![](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/raw/master/wiki/html5/Pant-03.gif)

### Instalando extensiones

El editor Atom tiene multitud de **extensiones** (plug-ins) que nos hace la vida más fácil. Algunas vienen ya instaladas y otras se instalan desde el propio editor. Utilizaremos **tres extensiones** para trabajar con **html**, que nos permitirán **visualizar** la página, **autocompletado** de etiquetas y **resaltado** de sintáxis:
* *atom-html-preview*
* *autocomplete-html*
* *language-html*

Puede que algunas ya estén instaladas. Vamos a **comprobarlo** abriendo las **preferencias del Atom**, en **Edit/Preferences**

![](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/raw/master/wiki/html5/pant-05.png)

Para ver los **paquetes** que están **instalados** le damos a la opción **Packages**. En la casilla donde pone **Installed Packages** escribimos **html**, para buscar qué paquetes hay instalados relacionados con **html**

![](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/raw/master/wiki/html5/pant-06.gif)

En este ejemplo hay dos paquetes instalados: *autocomplete-html* y *language-html*, pero nos falta el tercero: **atom-html-preview**. Vamos instalarlo. Nos vamos a las **preferencias** y le damos a la opción de **Install**. Ahí hacemos la búsqueda: "preview html" por ejemplo, y nos aparece el paquete. Pinchamos en el **botón de Install**

![](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/raw/master/wiki/html5/pant-07.gif)

**Repetir** el proceso con las extensiones que no estén instaladas

### Abriendo el fichero html "hola mundo"

Vamos a **abrir** nuestro primer ejemplo "Hola mundo" en html, para comprobar que **Atom** y sus **extensiones** están **funcionando correctamente**. Descargar este fichero: [hola.html](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/raw/master/wiki/html5/Download/hola.html)

Lo abrimos desde **Atom** desde la opción **File/Open File**:

![](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/raw/master/wiki/html5/pant-08.png)

Nos aparecerá una ventana para indicar el fichero. Buscamos **hola.html** y pichamos en **Abrir**

![](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/raw/master/wiki/html5/Pant-09.gif)

Se nos abrirá el fichero. Como tenemos las **extensiones instaladas**, veremos que las **etiquetas html** salen en un **color diferente**. Si movemos el **puntero del ratón** por la zona de la izquierda nos aparecerá una flecha para **desplegar** el contenido del **directorio** donde se encuentra **hola.html guardado**

Vamos a comprobar la **previsualización** de ficheros HTML. Nos vamos a la opción **Packages/Preview HTML/Enable Preview**. Aparece un **panel a la derecha** con el contenido del fichero **renderizado**, tal cual lo veríamos en una página web

![](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/blob/master/wiki/html5/Pant-10.gif)

**¡Ya estamos listos para hacer documentos HTML!**

## Visualizando el documento en el navegador

Los **ficheros html** los escribimos con un **editar de texto**. Para visualizarlos, bien usamos el **previsualizador del Atom** o bien hacemos **doble click** directamente en el **fichero .html** desde el **navegador de archivo**: se nos abrirá automáticamente en el **navegador** y se renderizará el documento.

![](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/raw/master/wiki/html5/Pant-11.gif)

# Nuestro primer documento

Vamos a crear nuestro primer **documento en html**. 

## Escribiendo en HTML

Lanzamos el Atom y le damos a la opción **File/New File**. A continuación bajamos a la **parte inferior** y seleccionamos el tipo de documento: **html**. Por defecto está "Plain text" (Texto plano). Si escribimos html en ese modo, no se realizará el resaltado de sintáxis ni tampoco la previsualización

![](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/raw/master/wiki/html5/Pant-12.gif)

El ejemplo que vamos a probar es el **hola mundo** que hemos visto en el apartado anterior, pero lo vamos a escribir desde 0 en Atom. El **código** es:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>ola k ase</title>
  </head>
  <body>
     <h1>Ola k ase</h1>
     <p>Páginas web o k ase</p>
  </body>
</html>
```
Afortunadamente, las **extensiones** que hemos instalado nos van a facilitar mucho la vida y **NO** es necesario escribir todo el código. Atom tiene una cosa llamada fragmentos ([Snippets](http://flight-manual.atom.io/using-atom/sections/snippets/)) que se activan al escribir el comienzo de las etiquetas html. Por ejemplo, comenzamos escribiendo las **letras ht** (de html) y automáticamente se nos despliega un menú con la etiqueta html. Si le damos a la tecla TAB (o pulsamos enter) nos aparecerá una plantilla del documento html, con el cursor situado en la etiqueta Title, listo para que lo escribamos. Luego le volvemos a dar al **TAB** y se nos coloca el cursor dentro del cuerpo (**NOTA**: cuando aparece una ventana inferior, la podemos desactivar con la tecla ESC)

![](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/raw/master/wiki/html5/Pant-13.gif)

Lo mismo ocurre para escribir el **encabezado inicial**. Al teclear **h1** y darle al **TAB** nos aparecen automáticamente las etiquetas de apertura y cierre. Y para escribir un párrafo, lo mismo, le damos a la **p**, sale el menú y pulsamos **TAB**. Luego rellenamos el párrafo

## Visualizando el documento

Grabamos el documento dándole a **File/save** y abrimos la **previsualización html**, como ya hemos visto: opción **packages/preview HTML/enable preview**. Nos aparecerá una nueva pestaña con el renderizado del página html que estamos haciendo

![](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/raw/master/wiki/html5/Pant-14.png)

Una vez abierto, se nos **refrescará automáticamente** cada vez que hacemos algún **cambio en la página**

![](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/raw/master/wiki/html5/Pant-15.gif)

## Entendiendo las etiquetas

En HTML damos **estructura a los contenidos**. No nos interesa el estilo en el que se muestra en el navegador (los estilos se establecen con **CSS**, que veremos más adelante). Para estructura la información se utilizan **etiquetas**

El documento comienza por la etiqueta **\<!DOCTYPE html>**

```html
<!DOCTYPE html>
```
Es una **etiqueta especial** que se pone sólo al **principio**, que indica que se trata de un documento de tipo **HTML5**. A continuación se escribe el contenido del documento delimitado por las etiquetas **\<html>** y **\</html>**

```html
<html>
  contenido de mi documento html...
</html>
```

El contenido se divide en dos partes. Por un lado tenemos la información que **queremos mostrar**, que denominamos **cuerpo** (*body*). Por otro lado está la **información sobre el propio documento**, que no se muestra al visualizarlo. Lo denominamos **cabeza** (*head*) 

La **cabeza** está delimitada por las etiquetas **\<head>** y **\</head>**

```html
<head>
  Aquí va la cabeza del documento...
</head>
```

La cabeza es **opcional**. En este ejemplo establecemos el **tipo de codificación** de los caracteres a **utf-8**, para poder incluir la letra **ñ** o vocales con tildes: á,é, í, ó, ú

```html
<meta charset="utf-8">
```
También indicamos con las etiqueta **\<title>** y **\</title>** el **título del documento**, que el navegador lo usará para nombrar la pestaña

![](https://github.com/Obijuan/URJC-Gsyc-2018-CSAAI-App-audiovisuales-internet/raw/master/wiki/html5/Pant-16.png)

Dentro del cuerpo colocamos toda la información que queremos que aparezca en la página, de manera estructurada. Para el **encabezamiento principal** usamos las etiquetas **\<h1>** y **\</h1>**. Para los encabezados secundarios usamos las etiquetas **\<h2>** hasta **\<h6>**

Cada **párrafo del texto** lo incluimos entre las etiquetas **\<p>** y **\</p>**

Existen muchas más etiquetas. En este apartado sólo se ha hablado de las que hemos usado en nuestro "hola mundo"

# Tutoriales del W3C

Para **aprender más** sobre HTML y familiarizarse con las diferentes etiquetas, es muy recomendable utilizar [este tutorial de HTML del W3shool](https://www.w3schools.com/html/default.asp), creado por el W3C. Está en inglés, pero es muy didáctico y sencillo, con muchísimos ejercicios para practicar

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Créditos

* **Logo de html5**: De W3C, CC BY 3.0, https://commons.wikimedia.org/w/index.php?curid=12736763

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)

