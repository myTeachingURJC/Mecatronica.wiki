![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Portada/Portada.png)  

# Sesión Laboratorio 2-bis

* **Tiempo**: 2h
* **Fecha**: Martes, 27 de Septiembre de 2022
* **Objetivos de la sesión**: 
  * Introducción al diseño 2D
  * Formato SVG
  * Tutorial de Inkscape
  * Primeros diseños con Inkscape
  * ¡Practicar!

## Contenido 

* [Introducción](#introducci%C3%B3n)  
  * [Gráficos generados por ordenador](#gr%C3%A1ficos-generados-por-ordenador)  
    * [Mapa de bits](#mapa-de-bits)
    * [Gráficos vectoriales](#graficos-vectoriales)  
  * [El formato SVG](#el-formato-svg-scalable-vector-graphics)  
* [El programa Inkscape](#el-programa-inkscape)  
  * [Arrancando el Inkscape la primera vez](#arrancando-el-inkscape-la-primera-vez)  
  * [Ficheros de configuración](#ficheros-de-configuraci%C3%B3n)  
  * [Menú de ayuda y tutoriales](#men%C3%BA-de-ayuda-y-tutoriales)  
  * [Movimientos básicos](#movimientos-b%C3%A1sicos)  
* [Tutorial de Inkscape](#tutorial-de-inkscape)  
  * [Comenzamos: Crear un documento nuevo](#comenzamos-crear-un-documento-nuevo)  
  * [Configurando la página](#configurando-la-p%C3%A1gina)  
  * [Usando formas: Rectángulo](#usando-formas-rect%C3%A1ngulo)  
  * [Guardando el dibujo](#guardando-el-dibujo)  
  * [Estableciendo el color del fondo de los rectángulos](#estableciendo-el-color-del-fondo-de-los-rect%C3%A1ngulos)  
  * [Moviendo objetos](#moviendo-objetos)  
  * [Escalando objetos](#escalando-objetos)  
  * [Seleccionando objetos](#seleccionando-objetos)  
  * [Borrando objetos](#borrando-objetos)  
  * [Reto 1: Dibujar un robot con rectángulos](#reto-1-dibujar-un-robot-con-rect%C3%A1ngulos)   
  * [Rotando objetos](#rotando-objetos)  
  * [Deshaciendo cambios](#deshaciendo-cambios)  
  * [Duplicando objetos](#duplicando-objetos)  
  * [Reto 2: Cadena de eslabones rectangulares](#reto-2-cadena-de-eslabones-rectangulares)  
  * [Rectángulos con esquinas redondeadas](#rect%C3%A1ngulos-con-esquinas-redondeadas)  
  * [Propiedades de los objetos: Trazo y relleno](#propiedades-de-los-objetos-trazo-y-relleno)  
  * [Activar / Cambiar el color del trazo](#activar--cambiar-el-color-del-trazo)  
  * [Cambiando el grosor del trazo](#cambiando-el-grosor-del-trazo)  
  * [Eliminando el relleno](#eliminando-el-relleno)  
  * [Reto 3: Cadena de eslabones y redondeados y sin relleno](#reto-3-cadena-de-eslabones-redondeados-y-sin-relleno)  
  * [Usando formas: Círculo/elipse](#usando-formas-c%C3%ADrculoselipses)  
  * [Elipse completa, sector, arco abierto y arco cerrado](#elipse-completa-sector-arco-abierto-arco-cerrado)  
  * [Trayectos](#trayectos)  
    * [Trayectos rectos](#trayectos-rectos)  
    * [Creando trayectos cerrados](#creando-trayectos-cerrados)  
    * [Bordes y relleno](#bordes-y-relleno)  
    * [Editando los nodos](#editando-los-nodos)  
* [¡A practicar!](#a-practicar) 
  * [Reto 4: Cabeza de un robot](#reto-4-cabeza-de-un-robot)  
  * [Reto 5: Dibuja un eslabón utilizando guías y ajustes a elementos](#reto-5-dibuja-un-eslab%C3%B3n-utilizando-gu%C3%ADas-y-ajustes-a-elementos)  
  * [Reto 6: Dibuja un eslabón con medidas](#reto-6-eslab%C3%B3n-con-medidas)  
  * [Reto 7: Cadena cinemática](#reto-7-cadena-cinem%C3%A1tica)  
  * [Reto 8: Calcando a Pepper](#reto-8-calcando-a-peper)  
* [Resumen de tareas a realizar](#resumen-de-tareas-a-realizar)  
* [Conclusiones](#conclusiones)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

# Introducción

En esta sesión veremos técnicas y conceptos de **diseño 2D**, que practicaremos con el programa de dibujo vectorial **Inkscape**

## Gráficos generados por ordenador

Los ordenadores, desde hace muchas décadas, nos permiten **definir**, **almacenar** y **mostrar** información gráfica. Es lo se denomina **Gráficos generados por ordenador**. Las imágenes se pueden definir y almacenar de diferentes maneras. Las clasificaremos en estos **dos tipos**: 
**Mapas de bits** y **gráficos vectoriales**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Intro-01.png)  

### Mapa de bits

Las imágenes están formadas por una **rejilla de píxeles**. Reciben también el nombre de [imágenes ráster](https://en.wikipedia.org/wiki/Raster_graphics) (o imágenes de pixels). Son las imágenes originales, utilizadas desde el principio de la existencia de los ordenadores. En los ordenadores retro, de baja resolución, se pueden ver todos los píxeles que componen la imagen

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Intro-02.png)

En los ordenadores actuales, con **más resolución**, los píxeles no se aprecian. PERO la imagen sigue estando formada por píxeles, por lo que si se hace **zoom**, se podrán ver. En esencia, son **imágenes discretas**, generadas mediante la unión de **píxeles individuales**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Intro-03.png)

Estas imágenes se almacenan en **memoria** en su **formato crudo** (raw): Una tabla (array) en la que cada elemento contiene el **color de un pixel**

En esta figura se representa esta idea, con un ejemplo en el que se usa **1 bit** para representar a cada **píxel**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Intro-05.png)

Esta imagen de ejemplo está formada por 8 filas y 11 columnas de píxeles. En cada posición hay un bit que indica si el píxel está **encendido** (1) o **apagado** (0). Cada uno de estos bits se almacena en un array de 8x11

La cantidad de bits usados para representar un pixel se denomina **profundidad**. En este ejemplo, al usar 1 bit de profundidad, sólo se pueden representar imágenes en un único color (monocromo) 

Este **array de bits** en la memoria se vuelca a **fichero** para su almacenamiento en el disco duro. Si se almacena *directamente*, sin ningún tipo de conversión, es lo que se llama una imagen en formato crudo: igual que como está en memoria. Las imágenes en crudo ocupan mucho espacio. Estos ficheros suelen tener la extensión .raw, .bin, .hex...

Otra posibilidad es comprimir la información y luego almacenarla en el fichero. Cada formato de fichero tiene su propio algoritmo de compresión. Los ficheros tienen las extensiones .jpg, .gif, .png...

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Intro-06.png)

### Graficos vectoriales

En los **graficos vectoriales** se puede hacer *zoom* sin ver los píxeles. Esto es posible porque están definidos por **elementos geométricos**: rectas, curvas, polígonos... en vez de píxeles discretos

En esta figura se muestra gráficamente la **diferencia** entre las **imágenes por mapas de bits**, y **los gráficos vectoriales**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Intro-04.png)

Las **pantallas** están contruidas físicamente mediante píxeles (por ejemplo LEDs). Es decir, que son de **naturaleza discreta**. Por eso las imáganes de píxeles se proyectan directametne en las pantallas

Pero en el caso de las **imágenes verctoriales** hay que hacer un **procesado**. Los elementos geométricos se procesan según la vista actual de la figura (mayor o menor zoom) y se obtiene el **mapa de bits** correspondientes. Esta mapa de bits es el que se muestra en la pantalla

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Intro-07.png)

En esta figura se muestra un **ejemplo** en el que se dibuja una circunferencia. Vectorialmente está definida mediante **4 parámetros**: La posición del centro *(x,y)*, el radio (*r*), y el grosor del trazo (*th*). La imagen que se muestra en la pantalla del ordenador se **recalcula** según la vista. Así, en la **vista 1**, se meustra la figura completa. Sin embargo, en la **vista 2** se visualiza sólo un segmento de la circunferencia. En ambos casos la imagen correspondiente se **recalcula** a partir de los parámetros 

## El formato SVG: Scalable Vector Graphics

El [formato SVG](https://es.wikipedia.org/wiki/Gr%C3%A1ficos_vectoriales_escalables) es un estándar internacional abierto, creado por el W3C, para la definición de **gráficos 2D vectoriales**

La docuentación del estándar se encuentra en esta web: [SVG 2, del W3C](https://www.w3.org/TR/SVG/Overview.html)  

Los **ficheros SVG** son **archivos de texto** en **XML**. Esto permite modificarlos usando cualquier **editor de texto**. También generarlos desde nuestros programas

Este es un **ejemplo** en el que se dibuja un círculo azul (Ejemplo tomado de [Esta página de wikipedia](https://es.wikipedia.org/wiki/Gr%C3%A1ficos_vectoriales_escalables))

```svg
<svg viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg" >
    <title>Estructura basica del SVG</title>
    <style>
        .circle {fill: blue}
    </style>
    <circle class="circle" cx="5" cy="5" r="5" />
</svg>
```

Creamos un fichero de texto llamado, por ejemplo, `Ex-01.svg`. Lo puedes meter, si quieres, en tu repositorio personal, para hacer pruebas. Si lo creamos con **vscode**, se nos resaltará la sintáxis:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/svg-01.png)

Guardamos el ficheros y lo visualizamos desde el **explorador de ficheros**. Veremos cómo se renderiza el icono en Linux. Si hacemos doble click se abre un visualizador para verlo. Hacemos zoom para observarlo de cerca:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/svg-02.png)

También se puede ver **directamente desde el navegador**:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/svg-03.png)

# El programa Inkscape

El [Inkscape](https://inkscape.org/) es un programa de **dibujo 2D**, para crear **gráficos vectoriales**, que utiliza el `SVG` como **formato nativo**. Se usa sobre todo para **dibujos artísticos**. NO es una herramienta específica de **Dibujo técnico**, pero contiene herramientas que nos son útiles para tareas más técnicas

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Inkscape-01.png)

Es un programa **libre y multiplataforma**, por lo que pertenece al **patrimonio tecnológico de la humanidad**. Esto significa que está diponible para que cualquiera lo pueda **estudiar**, **usar**, **modificar**... El código está disponible en [su repositorio de GitLab](https://gitlab.com/inkscape/inkscape):

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Inkscape-02.png)

Pasemos unos minutos **cotilleando el código**, y viendo los **últimos commits**. ¿Por qué?. Porque podemos 😎️

La **versión** que vamos a utilizar en el curso 2022-2023 es **Inkscape 1.2.1**

## Arrancando el inkscape la primera vez

La **primera vez** que arrancas Inkscape te aparecerá una **ventana** como la siguiente

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Inkscape-03.png)

Por defecto se configura con la apariencia que tengas en tu sistema operativo. Yo tengo el tema **dark** por defecto, por lo que me aparece en oscuro. Dejamos las opciones que vienen por defecto, y pinchamos en **Guardar**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Inkscape-04.png)  

En la siguiente pantalla pinchamos en **Gracias**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Inkscape-05.png)  

Por último desmarcamos la casilla que pone **Mostrar esto siempre**, para que nos vuelva a aparecer esta pantalla de Bienvenida, y pinchamos en **Documento nuevo**

Ahora nos aparece la ventana principal, donde ya podemos dibujar. Fíjate en los iconos señalados en la parte superior

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Inkscape-06.png)

Según cómo sea tu pantalla, te pueden aparecer en la parte de la derecha, en vertical o bien en la parte superior. A mí me gusta tenerlos en la parte superior. Si te **aparecen en la derecha**, ve a la opción `Ver` y **desmarca** la casilla que pone **Pantalla Ancha** 

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Inkscape-07.png)

**¡¡Ya estamos listos para dibujar!!**

## Ficheros de configuración

La **configuración** actual de Inkscape se guarda la **carpeta inkscape** que en Linux se encuentra en tu carpeta de usuario (Home), dentro de la carpeta `.inkscape`. Así por ejemplo, en mi máquina está en la ruta `/home/obijuan/.config/inkscape` 

Para saber dónde está **tu configuración**, ve al menú `Edición/Preferencias`:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Inkscape-08.png)

En la ventana que aparece, pincha en `Sistema` y podrás ver las rutas de la carpeta de configuración y de resto de **ficheros de configuración**:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Inkscape-09.png)

La carpeta `inkscape` la puedes **borrar con seguridad**. Perderás la configuración actual, pero podrás arrancar Inkscape de nuevo con su **configuración por defecto**

## Menú de Ayuda y tutoriales

En el menú de `Ayuda` encontramos mucha información útil (aunque en inglés), para comenzar los primeros pasos. En concreto, hay unos **Tutoriales** de arranque, que en realidad son **dibujos** creados con el propio Inkscape. Vamos a cargar el primero: **El tutorial básico**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Inkscape-10.png)

Se nos abre una **ventana nueva** de **Inkscape** y se carga el documento con el **tutorial básico**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Inkscape-11.png)

## Movimientos básicos

Sguimos con el **Tutorial básico** abierto. Lo usaremos como primer elemento para practicar la **navegación**

Usando la **rueda del ratón**, desplazamos el documento hacia **arriba y hacia abajo**. También podemos usar la **barra de desplazamiento lateral**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Inkscape-12.png)

Si apretamos la tecla `Ctrl` y a la vez damos a la **rueda del ratón** hacemos un **zoom** hacia **dentro** o hacia **afuera**. Se hace hacia donde esté situado el **puntero del ratón**:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Inkscape-13.gif)

Si mantenemos **pulsada la rueda** y **arrastramos el ratón**, nos movemos por el documento hacia la dirección del ratón

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Inkscape-14.gif)

Al navegar por un dibujo solemos utilizar esos dos movimiento: **Zoom para acercarnos** y luego el **desplazamiento** para ver los objetos situados alrededor

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Inkscape-15.gif)

# Tutorial de Inkscape

Vamos a practicar con el Inkscape, aprendiendo las acciones básicas

## Comenzamos: Crear un documento nuevo

Partimos del documento actual, en el que hemos cargado el **Tutorial básico**. Vamos a crear un documento nuevo donde empezaremos a crear nuestros propios dibujos. Pinchamos en el icono indicado, o bien en **Archivo/Nuevo**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-01-nuevo-doc.png)

Se abre una ventana nueva donde podemos ver una zona blanca: Es la **página** donde vamos a dibujar

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-02-nuevo-doc.png)

## Configurando la página

La página por defecto es una **Din A4**. Para verlo o modificarlo pinchamos en el icono de la parte inferior izquierda, y luego, en la parte superior podemos ver la **página actual**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-03-pagina.png)

Con el icono que está a la derecha del tipo de página, cambiamos a modo **apaisado/vertical**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-04-pagina.png)

Pulsando en la fecha de la derecha nos aparece un menú para seleccionar el **tipo de página**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-05-pagina.png)  

Vamos a seleccionar, por ejemplo, un tamaño **Din A5** (Cuartilla)

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-06-pagina.png)

La nueva hoja la vemos en la parte superior izquierda

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-07-pagina.png)

Para establecer un tamaño personalizado simplemente hacemos clic en el tipo de página y escribimos las nuevas dimensiones, usando las unidades que necesitemos (mm, cm...). Por ejemplo, vamos a establecer una **hoja de 10x20cm**:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-08-pagina.gif)

Así es como nos queda:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-09-pagina.png)

Volvemos a cambiar al tamaño por defecto: **Din A4** para continuar con el tutorial

## Usando formas: Rectángulo

Vamos a crear nuestra primera **forma**: Un objeto rectangular. Se denomina **forma** porque NO ES UN OBJETO SIMPLE, sino que es paramétrico. No está definido por su puntos, sino por sus **parámetros**

Para crear un rectángulo pinchamos en el icono indicado en esta figura. El **cursor** cambiará de forma, y nos aparecerá **una cruz** y un mini-rectángulo de color negro. El fondo de este rectángulo nos indica el color actual de relleno del rectángulo. Esto depende del color que tengamos selecionado previamente

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-10-rectangulo.png)

Si es la primera vez, tendremos seleccionado el **color negro**

Para dibujar el rectángulo nos situamos en la página en el lugar donde queremos color la **esquina superior izquierda del rectángulo**, apretamos el botón izquierdo del ratón y lo arrastramos hasta la posición de la **esquina inferior derecha del rectángulo**. Nos aparecerá un rectángulo negro (si es que era el color seleccionado)

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-11-rectangulo.png)

Una vez terminado, este rectángulo **queda seleccionado** y en **modo edición** por eso vemos dos cuadrados pequeños en las esquinas, y un círculo. Sirven para cambiar los parámetros del rectángulo (dimensiones y redonde de las esquinas). Pero ahora no lo vamos a hacer. Para salir del modo edición pulsamos la tecla **ESC**. Así es como nos queda:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-12-rectangulo.png)

¡Ya tenemos Nuestro primer dibujo! 😎️

En esta animación se muestra el proceso completo:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-13-rectangulo.gif)

## Guardando el dibujo

Vamos a guardar el dibijo para no perderlo. Pinchamos en el menú **Archivo/Guardar**, o bien le damos al icono mostrado en el pantallazo, o pulsamos el **atajo Ctrl-S**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-14-save.png)

Se nos abre una ventana nueva. En la parte superior escribimos el **Nombre del fichero**. Escribiremos: `Dibujo-01.svg` y pinchamos en el botón de **Guardar**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-15-save.png)

El fichero se ha guardado en **Formato SVG**. Ahora vemos su nombre en la **parte superior de la ventana**:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-16-save.png)

## Estableciendo el color del fondo de los rectángulos

Con la herramienta de creación de rectángulos seleccionada (apartados anteriores) pinchamos en la parte inferior en el recuadro con el color que queramos. En este ejemplo pinchamos en el **Rojo**. El cursor tendrá forma de **cruz** con un rectángulo del color seleccionado

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-17-rect-color.png)

Las flejas que apuntan hacia arriba y hacia abajo en la parte derecha de los colores nos permiten obtener más colores para elegir

Dibujamos **otro rectángulo**, debajo del anterior. Nos sale en **color rojo** (que es el que teníamos seleccionado)

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-18-rect-color.png)

Vamos ahora a cambiar el color del rectángulo negro. Para ello pinchamos en la herramienta de **Selección**, y luego hacemos click sobre el rectángulo negro, que quedará **seleccionado**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-19-rect-color.png)

Sabemos que está seleccionado porque aparecen **flechas** en todo su perímetro. Ahora pinchamos en el nuevo color que queremos para el rectángulo, por ejemplo el **azul**. El rectángulo cambia al nuevo color

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-20-rect-color.png)

Si pulsamos **ESC** la selección se elimina, y vemos cómo queda el dibujo:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-21-rect-color.png)

## Moviendo objetos

Los rectángulos creados (así como cualquier otro dibujo que hayamos hecho) se puede cambiar de posición muy fácilmente. Al pasar el cursor por encima de un objeto, su icono cambia y aparecen unas flechas (NO hace falta que esté previamente seleccionado)

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-22-rect-color.png)

Ahora simplemente apretamos el botón izquierdo del ratón y lo arrastramos. El rectángulo se moverá junto con el cursor. Lo colocamos en la nueva posición y dejamos de apretar el botón. El rectángulo se coloca en la nueva posición y aparece **seleccionado**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-23-move.png)

En esta **animación** lo vemos en acción:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Tut-24-move.gif)

## Escalando objetos

Los rectángulos que tenemos en nuestro dibujo los podemos **escalar**. Para ello basta con seleccionarlos y **arrastras las flechas** que aparecen en los **perímetros**. Con ellas podemos cambiar las dimensiones horizontales, verticales o ambas. El proceso lo puedes ver en esta animación

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-25-scale.gif)  

## Seleccionando objetos

Tanto los **desplazamientos** como los **escalados** los podemos aplicar a **varios objetos** a la vez. Activamos la herramienta de selección, pinchamos en la esquina superior izquierda de la **región a seleccionar** y arrastramos el cursor. Durante el proceso nos aparece un **rectángulo** que limita la zona de selección. Al soltar el botón todos los elementos que estaban totalmente contenidos en esta zona aparecerán seleccionados. Veremos que aparecen las **flechas de escalado** en el perímetro

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-26-multiple-select.gif)  

Ahora ya podemos bien escalar ambas figuras o bien desplazarlas, de la misma forma que lo hacemos con un objeto individual:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-27-multiple-move-scale.gif)  

## Borrando objetos

Cualquier objeto seleccionado se borra pulsando la tecla `del`, `supr` o bien abriendo las propiedades con el botón derecho y seleccionando **Eliminar**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-57-arc.gif)  

El mecanismos es el mismo para borrar varios objetos. Basta con seleccionarlos todos y pinchar en eliminar

## Reto 1: Dibujar un robot con rectángulos

Dibujo un boceto de un robot usando sólo **rectángulos**. Para ello los tendrás que **mover**, **escalar** y **cambiar de color**. Guárdalo en un fichero y súbelo a tu repositorio personal de mecatrónica. Da rienda suelta a tu creatividad. No pasa nada si el dibujo es muy básico. Recuerda que somos ingenieros, no artistas 😉️

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/tut-reto-1-robot-rectangulos.png)  

## Rotando objetos

Los objetos se pueden rotar. Primero pinchamos en ellos para seleccionarlos. Entramos en el modo de escalado. Si pinchamos una segunda vez, pasamos al **modo de rotación**. En este modo veremos que en las esquinas aparecen unas **flechas curvadas**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-28-rot1.png)  

Si **arrastramos** una de estas flechas y luego soltamos, realizamos la **rotación del objeto**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-28-rot2.png)  

El proceso se muestra en la siguiente animación:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-29-rot.gif)  

En el modo rotación vemos que aparece una **cruceta**: nos indica el **centro de rotación**. La podemos arrastrar hacia donde queramos para cambiarlo. En esta animación lo vemos en funcionamiento

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-30-rot-centro.gif)  

## Deshaciendo cambios

En cualquier momento podemos **deshacer** los últimos cambios. Por ejemplo, nos puede ocurrir que al rotar una figura no lo hagamos correctamente, y queramos volver a la situación inicial para repetir esta rotación. Basta con apretar el icono de **deshacer** (undo) en la parte superior

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-31-undo.png)  

Obtenemos el mismo efecto si apretamos las teclas **Ctrl-Z**. En ambos casos nos volverá a la situación anterior, previa a la rotación:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-31-undo-2.png)  

En esta **animación** lo vemos en funcionamiento:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-32-undo.gif)  

## Duplicando objetos

Cuando estamos diseñando y dibujando, muchas veces queremos **reutilizar objetos** que hemos creado previamente y modificarlos. Para ello tenemos que **duplicar** los objetos. Esto se hace **seleccionando el objeto** a duplicar (que pueden ser varios) y pinchando en el icono **Duplicar** (Que también está en el menú Edición/Duplicar). Para ir más rápido, se utiliza el atajo **Ctrl-D**

También está accesible en el menú contextual que aparece al apretar el botón derecho del ratón:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-32-dup.gif)  

## Reto 2: Cadena de eslabones rectangulares

Para practicar la **rotación**, la **duplicación** de objetos y en general todo lo que hemos aprendido hasta ahora te propongo que dibujes la siguiente cadena de eslabones. Hazlo lo más parecido posible. Todos los eslabones tienen las mismas dimensiones. Se diferencian en el color, la posición y la rotación

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/tut-reto-2.png)  

## Rectángulos con esquinas redondeadas

Los rectángulos que dibujamos, o cualquiera de las otras formas disponibles (que veremos más adelante) tienen unos **puntos especiales** o **nodos** que permiten cambiar parámetros de su geometría

Para acceder a estos puntos pinchamos en el icono de la izquierda que dice **Herramienta Nodo**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-33-nodo-tool.png)  

Si ahora pinchamos en uno de los rectángulos de nuestro dibujo, por ejemplo en el rojo, nos aparecen sus puntos principales (nodos)

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-34-nodos-rect.png)  

El punto con forma de X nos indica el **centro** del rectángulo. Es un nodo que NO podemos cambiar. Los nodos cuadros situados en las esquinas superior izquierda e inferior derecha nos determinan la altura y la anchura del rectángulo. Por último, el **nodo circular** de la esquina superior derecha nos establece el radio de redondeo para las esquinas. Por defecto este radio es de 0 (esquinas NO redondeadas)

Si arrastramos este nodo, vemos cómo las 4 esquinas se redondean:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-35-nodos-rect.png)  

Aparece un nuevo nodo circular, debajo del anterior. La distancia entre ello indica el **radio de curvatura**

La **curvatura máxima** es la que hace que unos de los lados se transforme en un arco circular de 180 grados. En esta imagen se muestra un rectángulo con la curvatura máxima:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-36-nodos-rect.png)  

En esta **animación** se muestra el funcionamiento de los nodos de los rectángulos:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-37-nodos-rect.gif)  

## Propiedades de los objetos: Trazo y relleno

Todos los objetos que dibujamos tienen dos propiedades muy importante: el **trazo** y **el relleno**:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-38-stroke-fill.png)  

Ambas se pueden activar/desactivar. Los rectángulos que hemos creado hasta ahora tenían el relleno activado y el trazo desactivado. Cuando el relleno está desactivado el objeto está hueco (y se ve lo hay debajo)

Tanto el trazo como el relleno tienen asociado un color, en caso de estar activos. Esto se puede ver rápidamente en la esquina inferior izquierda

En este pantallazo se muestran tres rectángulos en el Inkscape. El de la parte superior está seleccionado. En la parte inferior izquierda vemos el color del relleno (cyan) y el del trazo (negro)

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-39-stroke-fill.png)  

Ahora seleccionamos el rectángulo rojo. No tiene trazo, sólo relleno. En la parte inferior nos indica que NO TIENE TRAZO (está desactivado), y que el relleno es rojo

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-40-stroke-fill.png)  

Por último seleccionamos el rectángulo de trazo azul, que no tiene relleno. En la parte inferior izquierda se indica que el trazo es azul y que NO hay relleno

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-41-stroke-fill.png)  

En esta **animación** lo vemos en funcionamiento:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-42-stroke-fill.gif)  

## Activar / Cambiar el color del trazo

Para **activar el trazo** basta seleccionar el rectángulo y **asignar un color al trazo**. Lo podemos hacer de muchas formas. La más rápida es pinchar en el color en la zona inferior de la ventana a la vez que se aprieta la tecla **Shift**. En esta **animación** lo vemos en funcionamiento

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-43-stroke-fill.gif)  

Otra forma es apretar **el botón derecho** del ratón sobre el color y seleccionar la opción **fijar trazo**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-44-stroke.gif)  

## Cambiando el grosor del trazo

Para cambiar el **grosor del trazo** seleccionamos el rectángulo y accedemos a la **ventana de propiedades de relleno y borde**, pinchando en el icono indicado. En la parte derecha nos aparecerá la **nueva ventana** con las propiedades distribuidas en pestañas

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-45-fill-properties.png)

Dentro de esta ventana hay 3 pestañas: **Relleno**, **Color del trazo** y **Estilo del trazo**. Pinchamos en esta última pestaña. En la priera fila está la propiedad para cambiar el ancho del trazo. Cambiamos las **unidades a píxeles** (px) y establecemos un ancho, de por ejemplo **5 píxeles**:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-46-fill-properties.png)    

## Eliminando el relleno

Para eliminar el relleno accedemos también a las **Propiedades de relleno y borde** y dentro de la ventana a la **pestaña de relleno**. Ahí pinchamos en el icono que tiene una **X**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-47-fill-properties.png)  

Esto elimina el relleno:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-48-fill-properties.png)  

También se puede hacer directamente pinchando en el icono con la **X** en la parte inferior izquierda:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-49-fill-properties.png)  

## Reto 3: Cadena de eslabones redondeados y sin relleno

El reto es modificar la cadena de eslabones del reto 2 para **eliminar el relleno**, **activar el trazo** con el color del relleno del eslabón ,establecer la anchura del trazo a **3 píxeles** y redondear los bordes a su máxima curvatura. Así es como deben quedar:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/tut-reto-3.png)   

## Usando formas: Círculos/elipses

Vamos a aprender nuestra segundo forma: Círculos/elipses. Pinchamos en el icono correspondiente de la izquierda. El cursor nos cambia mostrando un círculo del color seleccionado (azul en nuestro caso)

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-50-circulo.png)  

Si ahora arrastramos el cursor empieza el dibujo del círculo/elipse. Cuando lo soltamos se completa. Aparece con la configuración actual de fondo y trazo (en nuestro ejemplo trazo negro y fondo azul)

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-51-circulo.png)  

Para dibujar un círculo, el desplazamiento horizontal debe ser igual al vertical. Si apretamos la tecla **CTRL** mientras arraastramos el cursor, los saltos son discretos (y más grandes) y es más sencillo crear los círculos

En esta **animación** se crean diferentes formas elípticas/circulares

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-52-stroke.gif)  

El color del fondo y del trazo funciona igual que con los rectángulos

## Elipse completa, sector, arco abierto, arco cerrado

Las circunferencias/elipses se hacen por defecto cerradas, pero se pueden abrir y cambiar el modo en el que se conectan los extremos abiertos. Tenemos estos cuatro tipos:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-53-arcs.png)  

* **Círculo normal** (cerrado)
* **Arco**: círculo abierto, con los extremos sin conectar
* **Arco cerrado**: círculo abierto, con los extremos unidos mediante un segmento recto
* **Arco cerrado por los radios**: Círculo abierto, con los extremos unidos a través de dos radios

Al crear un círculo aparecen 3 nodos. Dos de ellos son cuadrados y sirven para establecer las dimensiones del círculo/elipse. El tercer nodo es circular y sirve para abrir el círculo

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-54-arcs.png)  

Al arrastrar el nodo para abrir el círculo, se nos iluminan nuevas opciones en la parte superior, que nos permiten cambiar a cualquiera de los otros modos. En este ejemplo se ha dejado el arco abierto:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-55-arcs.png)  

En esta **animación** se muestra el proceso completo, abriendo el círculo, mostrando todos los modos y volviendo al círculo inicial

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-56-arc.gif)  

## Reto 4: Usando las formas circulo/elipse dibuja los siguientes objetos

(TODO)  
* Comecocos
* Tarza + pedazo
* Vista superior de un eje aplanado
* Arco

## Trayectos

Los trayectos son los **elementos principales** de dibujo. Están formados por **nodos** (puntos) unidos mediante segmentos. Estos segmentos pueden ser **rectos** o **curvos**. Los trayectos pueden ser **abiertos** o **cerrados**

Los trayectos los creamos con la **herramienta Pluma**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-58-path.png)  

### Trayectos rectos

Los trayectos más sencillos son los **rectos**. Se trata de **nodos** unidos mediante **segmentos rectos**. Como primer ejemplo vamos a crear un trayecto con forma de letra M. Primero seleccionamos la **herramienta Pluma**. El ratón cambia para mostrar la pluma:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-59-path.png)  

Para situar el **primer nodo** del trayecto hacemos **click** con el **botón izquierdo** (OJO! NO ARRASTRAR!!)

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-60-path.png)  

Ahora posicionamos el ratón en el siguiente nodo y hacemos click. Movemos el ratón para situar el siguiente nodo

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-61-path.png)  

Repetimos el proceso hasta que llegamos al último nodo

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-62-path.png)  

Para finalizar hacemos **doble click**. Nos aparecerá el trayecto seleccionado (con el color del trazo actual)

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-63-path.png)  

Se quedan marcados los **nodos inicial** y **final**

En esta **animación** vemos la creación del trayecto:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-64-path.gif)  

### Creando trayectos cerrados

Los trayectos cerrados se hacen igual que los abiertos, pero en vez de finalizar con doble click, hay que **pinchar en el nodo inicial**. En esta animación se muestra un ejemplo de trayecto cerrado: **un triángulo**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-64-path-triangulo.gif)  

### Bordes y relleno

Igual que con las formas que conocemos: rectángulos y círculos, los trayectos tiene un **relleno** y un **borde** (o trazo). Se activan/cambian/desactivan de la forma que ya conocemos. También se pueden cambiar la anchura del trazo

Los trayectos abiertos se rellenan como si el nodo inicial y final estuviesen unidos, pero en realidad no lo están

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-66-path.png)  

### Editando los nodos

Para visualizar y modificar los nodos usamos la **herramienta nodo**. Al apretar sobre ella, con el trayecto seleccionado, veremos los nodos como **elementos cuadrados**, unidos por los **segmentos rectos**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-64-path.png)  

Los nodos se pueden **arrastrar** para colocarlos en una nueva posición

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-65-path.gif)  

Los nodos se eliminan **pinchando sobre ellos** para seleccionarlos y luego pulsando `del`, `supr` o bien el icono superior de **eliminar nodos**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-67-path.png)  

En esta **animación** se elimina un nodo, y luego se seleccionan y eliminan dos

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/Tut-68-path.gif)  

Si se pincha en un segmento se seleccionan automáticamente los dos nodos que une:

(TODO: Animación)

## TODO

* Tutorial sobre el uso de Inkscape
  * Multilineas
  * Figuras abiertas y cerradas
  * Práctica: Dibuja un tornillo plano
  * **Concepto**: Operaciones booleanas
  * **Concepto** Capas!!
  * **Conepto**: Agrupar/desagrupar
  * **Concepto**: Eje z (altura)
  * Uso de pag-up, home, end, pag-down
  * Edición de puntos: Añadir. Conectar. Desconectar
  * Puntos y pendientes: Curvas
  * Unir puntos/separarlos
  * Ajuste de puntos (Snap!)
  * Relleno con patrón
  * Guías
  * Vectorización manual de imágenes (copiar)

## Notas para la clase
* Trayectos
  * Si seleccionamos dos nodos contiguos podemos añadir un nodo nuevo entre medias
  * Si hay muchos nodos seleccionados se añaden nodos en sus puntos medios
  * Para añadir nodos en los extremos se usa la pluma
  * Trayectos abiertos/cerrados: 
    * Podemos pasar de uno a otro añadiendo o eliminado segmentos
    * También podemos abrir un trayecto cerrado en un nodo (un nodo se convierte en dos desconectados)
    * Dos nodos de un mismo segmento se pueden fusionar en uno
  * Ejemplo: Dibujando una estrella
  * Ejemplo: dibujando flechas
  * Reto 4: Mosaicos con figuras geométricas: Flechas, estrellas, triángulos...
  * **Trayectos curvos**: Las uniciones entre nodos son curvas. Usaremos curvas de bezier
    * Ej. Trébol de 4 hojas
      * Dibujar estrella de 4 puntas, que ya lo sabemos hacer
      * Suavizar los nodos externos: Los segmentos se convierten en curvas
    * Ahora tenemos dos tipos de nodos: esquinas y suavizados
    * Los tiradores definen la tangente a la curva y la "amplitud"
    * Hay muchos parámetros, de momento usaremos nodos suavizados simétricos: los tiradores tienen la misma amplitud en ambos lados
    * **Modo experto**: La herramienta pluma nos permite combinar segmentos rectos y curvos. Es muy potente, pero requiere un poco de práctica. Necesitamos manejarla bien para aplicar la **técnica de calcado**
    * Ej. Hacer el trébol de 4 hojas directamente con la pluma, sin editar los nodos
    * Ej. Hacer una nube
    * Reto 5: Dibuja los objetos con curvas: nube, flor, mano, cara
* Ténica de diseño: Geometría constructiva
  * Combinación de formas y objetos usando los operadores booleanos: union, diferencia, intersección
  * **Unión**: Añadir material
  * Ej. Unión un rectángulo con un círculo
  * Ej. Cabeza de mickey mouse: unión de cara con las orejas
  * Ej. Nube mediante la unión de círculos
  * Ej. Sección de un tornillo. Comentar problema de la unión de superficies tangentes: deben penetrarse un poco
  * **Intersección**: Partes comunes
  * Ej. Pupila: Intersección de 2 círcunferencias
  * Ej. Escudo: Intersección de 3 circunferencias
  * Ej. El escudo de la X
  * **Diferencia**: Eliminar manterial. ¡OJO! No conmutativa!! Primer objeto: objeto primitivo. Segundo objeto: taladro
  * Ej. A un rectángulo quitarle un círculo: Dibujamos primero el rectángulo, luego el círculo y restamos
  * Ej. A un círculo quitarle un rectángulo
  * Ej. Luna en cuarto menguante: Diferencia de dos circunferencias
  * Ej. Micky diablillo: Unir dos cuernos a una circunferencia
  * Ej. Anillo: Agujero en un círculo mediante diferencia. Esto crea dos trayectos: uno exterior y uno interior. Probara a rellenar. La parte interna no tiene material. Es un vaciado. Si lo pones encima de otro objeto se verá...
  * **Reto 6**: Dibuja las piezas del Tetris usando geometría constructiva
  * **Piezas y eje z**: Los objetos se colocan en orden, unos encima de otros
  * Abrimos la ventana de las propiedades del objeto: ahí vemos los objetos dibujados, y su orden
  * Con página arriba/abajo movemos los objetos
  * Esto ocurre dentro de cada **CAPA**
  * Podemos crear "Capas" para hacer más fácil nuestro diseño
* Técnica de diseño: Calcado de imágenes (vectorización manual)
  * La idea es usar una imagen png, que puede venir de nuestro móvil, por ejemplo, o de internet en general
  * Esta imagen la situamos en una capa inferior, y la bloqueamos
  * En la capa superior usamos la PLUMA para CALCAR los contornos
  * Ej. Vamos a hacer un Pikachu  
![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/pikachu.png)  
* **Diseño con precisión**: Inkscape NO ES UN PROGRAMA para diseño técnico. Pero incluye algunas técnicas para hacer dibujos con más precisión
  * **Ajuste** (snap): Nos acceder a puntos concretos: centros, puntos medios... 
  * Líneas auxiliares
  * Guías
  * Rejilla
* Conceptos finales:
  * Escribir texto
  * Flechas
  * Agrupar objetos






## ¡A Practicar!

Para practicar las diferentes técnicas de dibujo te propongo estos retos. Aprovecha además, para subirlos al repositorio **Mecatrónica-2023-2024**, e incluirlos en tu bitácora (en la wiki)

### Reto 5: Mosaicos de figuras geométricas

Para practicar la creación de trayectos compuestos de segmentos rectos, vamos a crear mosaicos o grupos de figuras geométricas: estrellas, triǵangulos, pentágonos, flechas...

No importa cómo quede. Lo importante es practicar y manejar los trayectos con soltura

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/tut-reto-4.png)  

### Reto 6: Objetos con curvas

Para practicar la creación de objetos con trayectos curvos (usando curvas de bezier) te propongo que hagas estos dibujos usando la herramienta de la pluma para generar los contornos

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/tut-reto-5.png)  

### Reto 7: Piezas del tetris

Dibuja las priezas del tetris utilizando la técnica de la **geometría constructiva**. Parte de un cuadrado (de cualquier dimensión) y mediante **duplicado** y **unión** crea las diferentes piezas:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L2-bis/tut-reto-6.png)  

### Reto 8: Cabeza de un robot

Dibuja esta cabeza de robot, lo más parecida posible (sin usar la técnica de calcado). El dibujo es un boceto, por lo que las dimensiones no importan. Hazlo lo más parecido que puedas, pero las proporciones pueden cambiar

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/Reto-1.png)

Para hacer las **antenas** dibuja primero una en **posición vertical** a partir de la **unión** de un **rectángulo** y un **círculo**. Luego **rótalo**, **cópialo** y aplica una **simetría en el eje y**


### Reto 9: Dibuja un eslabón utilizando guías y ajustes a elementos

Dibuja un eslabón similar a este. Las dimensiones pueden variar, y las proporciones, pero el eslabón debe ser geométricamente perfecto, compuesto por la **unión** de **dos círculos** en los extremos y un **rectángulo** central

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/Reto-2.png)

La clave están en usar **las guías** y **los ajustes a elementos** (snap). Crea un círculo y ajústale dos guías, una vertical y una horizontal que pasen por su centro. Luego ajusta otras dos guías que pasen por la parte superior y por la inferior

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/Reto-2-2.png)

**Copia** el círculo y muévelo al otro extremo. Coloca una **guía vertical** central. Añade el **rectángulo** central

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/Reto-2-3.png)

Aplica una **operación Booleana de Unión**. Coloca dos nuevos círculos encima, que hacen de alojamientos para el eje. **Agrúpalo** todo para que sea un único eslabón

### Reto 10: Eslabón con medidas

Haz este eslabón, de medidas exactas. Añade también las dimensiones y las líneas auxiliares, en una **capa** diferente

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/Reto-3-1.png)

### Reto 11: Cadena cinemática

Dibuja esta cadena cinemática, compuesta por los eslabones del reto 3 (mismas dimensiones). Une unos eslabones con otros utilizando los ajustes a elementos. Coloca el texto en una capa separada

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/Reto-4-1.png)

### Reto 12: Calcando a Peper

En este reto te propongo que crees tu propio robot Peper, usando la técnica de calcado. Esta es la imagen de cómo me ha quedado a mí. Yo no sé dibujar apenas, pero gracias al calcado puedo hacer cosas dignas 😀️

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/Reto-5-1.png) 

Esta es la imagen original para utilizar en el calcado:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/pepper_500x.webp)



## Resumen de tareas a realizar

- [ ] Instálate Inkscape 1.3
- [ ] Haz los ejemplos de la sesión presencial
- [ ] ¡Haz los retos!
- [ ] Mete todo tu trabajo en el repositorio Mecatronica-2023-2024 y en tu bitácora persona (¡Cuantos más commits, mejor!)  


## Conclusiones

TODO

# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Créditos

* **Logo de Markdown**: De Dustin Curtis - https://github.com/dcurtis/markdown-mark/tree/master/svg, CC0, https://commons.wikimedia.org/w/index.php?curid=31095459
* **Logo de SVG**: By W3C, CC BY-SA 4.0, https://commons.wikimedia.org/w/index.php?curid=89557878

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)