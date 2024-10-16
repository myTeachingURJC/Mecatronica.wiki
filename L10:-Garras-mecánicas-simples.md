![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/Portada/Portada.png)  

# Sesión 10: Garras Mecáncias simples

* **Tiempo**: 2h 
* **Objetivos de la sesión**:
  * Entender el funcionamiento mecánico de garras simples
  * Aprender técnicas de implementación de garras

# Contenido

* [Introducción](#introducci%C3%B3n)  
* [Método de inspiración. Pasos](#m%C3%A9todo-de-inspiraci%C3%B3n-pasos)  
* [Diseñando mi primera garra](#dise%C3%B1ando-mi-primera-garra)  
  * [Selección del elemento: nuestra mano](#selecci%C3%B3n-del-elemento-nuestra-mano)  
  * [Análisis de la pinza](#an%C3%A1lisis-de-la-pinza)  
  * [Síntesis del diseño](#s%C3%ADntesis-del-dise%C3%B1o)  
    * [Síntesis de las piezas en 2D](#s%C3%ADntesis-de-las-piezas-en-2d)  
      * [Dedo pulgar](#dedo-pulgar)  
      * [Dedo índice](#dedo-%C3%ADndice)  
      * [Maqueta de las piezas 2D](#maqueta-de-las-piezas-2d)  
    * [Síntesis de las piezas 3D](#s%C3%ADntesis-de-las-piezas-3d)  
      * [Importando imágenes en FreeCAD](#importando-im%C3%A1genes-2d-en-freecad)  
      * [Boceto del pulgar](#boceto-del-pulgar)  
      * [Pulgar: Versión 1](#pulgar-version-1)  
      * [Dedo índice: Versión 1](#dedo-%C3%ADndice-versi%C3%B3n-1)  
      * [Pinza versión 1](#pinza-versi%C3%B3n-1)  
      * [Pinza versión 2](#pinza-versi%C3%B3n-2)  
      * [Ensamblaje](#ensamblaje)  
  * [Construcción de la pinza simple](#construcci%C3%B3n-de-la-pinza-simple)  
    * [Lista de material](#lista-de-material)  
    * [Planos del pulgar](#planos-del-pulgar)  
    * [Planos del índice](#planos-del-%C3%ADndice)  
* [Estudiando el modelo alámbrico](#estudiando-el-modelo-al%C3%A1mbrico)  
* [Garra simple activa](#garra-simple-activa)  
  * [Servos](#servos)  
* [Autor](#autor)  
* [Licencia](#licencia)
* [Créditos](#cr%C3%A9ditos)
* [Enlaces](#enlaces)

# Introducción

Veremos algunas **estructuras sencillas** que nos permitirán **implementar** nuestras **propias garras**. Además de entender el **funcionamiento** y los **mecanismos implicados**, haremos hincapié en las **técnicas de diseño**. ¿Qué pasos tendría que seguir para implementar mi propia garra?. Hay muchas formas de hacerlo. En esta sesión veremos el **Método de la inspiración**

# Método de inspiración. Pasos

Una técnica de diseño muy efectiva es **la inspiración en el mundo real**. Nos fijamos en algún **mecanismo del mundo real** que nos resulte interesante. La naturaleza es una gran fuente de inspiración. Es lo que llamamos **Bioinspiración**

Los **pasos de diseño** son:

1. **Inspiración**. Buscar en el mundo real ejemplos de elementos que hagan cosas parecidas o similares a lo que yo quiero
2. **Seleccionar el elemento más sencillo**. De todos los elementos que se nos ocurran, nos quedamos con los más sencillos
3. **Análisis del elemento**: Partimos del elemento y lo vamos **simplificando** hasta quedarnos sólo con sus **partes esenciales**: eslabones y articulaciones
4. **Síntesis del diseño**: A partir de esas partes esenciales sintetizamos (construimos) piezas que repliquen su funcionalidad
5. **Construir y probar**

# Diseñando mi primera garra

¿Cómo diseño mi propia garra? Seguiremos el **método de la inspiración**

En el caso de una **garra** tenemos muchos **animales** en los que fijarnos. Pero no sólo en los que tienene pinzas, como los cangrejos, escarabajos, langostas... Las **mandíbulas** también son un ejemplo de un elemento que permite **agarrar**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/Intro-01-animales-pinzas.svg)  

Si te pones a pensar, seguro que se te ocurren muchas maneras de agarrar objetos. La cuestión es... ¿Cómo construir un mesanismo basado en ellos?

## Selección del elemento: Nuestra mano

De todos los elementos, hay uno muy cercano: **nuestra propia mano**. Nuestra mano es una garra muy buena, que nos permite manipular los objetos del mundo real. Pensamos en la manera más **simplificada** que tendríamos para agarrar: Usar **dos dedos**

Observamos nuestra mano. Apoyamos el **dedo pulgar** sobre una mesa y movemos el **dedo índice** hacia el pulgar, generando un movimiento de pinza

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-01.gif)  

## Análisis de la pinza

Miramos el movimiento de cómo funciona la **pinza de nuestra mano**, y sacamos estas conclusiones:

* Hay una **articulación** que hace que los dos dedos se muevan relativamente, cambiando su **ángulo** para abrirse o cerrarse  
* Los dos dedos son **móviles**, pero para agarrar podemos dejar **un dedo fijo**, y otro **móvil**  
* El dedo fijo es **el pulgar**
* El dedo móvil es **el índice**

El **análisis detallado** lo hacemos siguiente estos pasos:

1. **Sacar fotos**. Hacemos una **foto** de la mano con la **pinza abierta** y la **pinza cerrada**. Es importante NO cambiar la mano de posición. Lo recomendable es que alguien haga las fotos por nosotros (Para no mover la mano con la pinza)

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-01-fotos.svg)  

2. **Dibujar las manos** en Inkscape. Utilizamos la **técnica de calcado vectorial** de imágenes, que ya conocemos. 
  * Empezamos por la primera foto. Por ejemplo la **pinza cerrada**. Creamos una capa nueva e importamos la foto. Sobre esa capa colocamos otra, y empezamos el **calcado**, utilizando **trayectos** con **curvas de Bezier**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-03-calcado-pinza-cerrada.png)  

Sólo calcamos las partes que nos interesan. En este caso sólo los dos dedos: el **índice** y el **pulgar**. El resto de dedos los ignoramos

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-02-calcado-pinza-cerrada.svg)  

Para comprobar que tal nos ha salido la mano, la rellenamos de color "carne" y dibujamos algunas líneas interiores de los dedos. Esto en realidad no lo necesitamos para nuetro análisis, pero así la mano parece más real 😉

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-04-calcado-pinza-cerrada-relleno.svg)  

Repetimos lo mismo con la imagen de la pinza abierta. La calcamos y obtenemos su imagen vectorial

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-05-calcado-pinza-abierta-relleno.svg)  

Ponemos las dos imágenes juntas, para verlas mejor:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-06-calcado-pinza-abierta-relleno.svg)  

3. **Obtener los puntos de interés**: Articulación y extremos

**Superponemos** los dos dibujos. En la izquierda están con su color normal. En la derecha se han puesto aplicando una transparencia al de la capa superior para ver los dos superpuesto

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-07-superposicion.svg)  

Para obtener el **centro de rotación** dibujamos líneas rectas que definan las falanges de los dedos, nos quedamos con sus centros y los unimos. Su lugar de **intersección** nos da la posición aproximada de **la articulación** del dedo índice

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-08-superposicion-art.svg)  

El **dedo índice** lo simplificamos al máximo reduciendo el grosor de cada falange al mínimo: una línea recta. La punta del índice, que entra en contacto con el dedo gordo, la representamos mediante un círculo. La articulación la representamos también mediante un círculo. Es el **modelo alámbrico** del dedo índice

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-09-main-points.svg)  

El **dedo gordo** está también unido a la articulación. En el punto de contacto con el índice colocamos su **extremo**, y lo denotamos mediante un punto. Tiramos segmentos que unan los puntos medios de las falanges, y por último tiramos una línea vertical hacia la articulación. Este es nuestro **modelo alámbrico** del **dedo gordo**. Es el mismo para la pinza abierta y cerrada, ya que sólo se mueve el dedo índice: 

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-10-main-points.svg)  

Con esto concluye la **fase de análisis**: con el **modelo alámbrico** de nuestra **garra simple**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-11-alambrico.svg)  

## Síntesis del diseño

En la **fase de síntesis** creamos nuestra **garra simple** a partir del modelo alámbrico. Nuestro objetivo es diseñar **las piezas** de la garra, de manera que sea **fabricable**

Primero obtendremos las **piezas en 2D**, de forma aproximada, para luego crear **las piezas en 3D**

### Síntesis de las piezas en 2D

Nuestro punto de partida es el **modelo alámbrico**. A partir de él hay que diseñar la geometría de las piezas. ¡Hay infinitas piezas!. Nuestra misión es **encontrar una de las infinitas soluciones**. Habrá que tomar muchas decisiones para acotar el diseño

Como hemos partido de nuestra mano, utilizaremos sus dimensiones para **engordar** los segmentos del modelo alámbrico. Una forma de proceder es la siguiente

#### Dedo Pulgar

Comenzamos por el **dedo gordo**, que sabemos que es fijo. Dibujamos una **circunferencia** que contenta el **punto de contacto** con el otro dedo y que se encuentre dentro del propio dedo

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-12-sintesis.svg)  

El **diámetro de esta circunferencia** es el que vamos a usar para la anchura de la pieza que hace de **dedo gordo**. Lo desplazamos horizontalmente al **codo** de la "L" y luego verticalmente a la **articulación**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-13-sintesis.svg)  

Dibujamos un **rectángulos** de altura el diámetro de las circunferencias, que una las dos circunferencias horizontales. Ponemos otro rectángulo para unir la circunferencia central con la superior

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-14-sintesis.svg)  

Hacemos **la unión** de las 3 cincunferencias y los dos rectángulos. Con ello generamos la **pieza final** del **dedo gordo**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-15-sintesis.svg)  

La rellenamos de un color para verla mejor, y que destaque

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-16-sintesis.svg)    

#### Dedo índice

Repetimos el proceso para **el dedo índice**. Partimos ahora de la misma circunferencia anterior, que está sobre la articulación

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-17-sintesis.svg)  

Ponemos más **circunferencias** en las falanges del dedo, de diferentes diámetros y otra en la punta

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-18-sintesis.svg)  

Añadimos **cuadriláteros** entre circunferencias consecutivas

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-19-sintesis.svg)  

Ahora unimos todos los elementos para obtener la pieza del **dedo índice**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-20-sintesis.svg)  

La coloreamos para que destaque:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-21-sintesis.svg)  

#### Maqueta de las piezas 2D

**¡Ya tenemos una maqueta de las piezas en 2D!**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-22-sintesis.svg)  

Tenemos que decidir **la escala**. La pinza podría ser muy grande o muy pequeña. Decicimos hacerla a la escala de la mano humano. Para ello hay que tomar una medida. Según mi mano, la longitud del pulgar hasta la proyección de la articulación es de unos **60mm** aproximadamente

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-23-sintesis-piezas2D.svg)  

### Síntesis de las piezas 3D

Ya tenemos una maqueta en 2D de las piezas, pero todavía no está el diseño resuelto. Nos falta darle volúmen y definir una unión entre las piezas que se pueda **construir**

Las piezas las vamos a diseñar en el banco de trabajo **Part Design** de FreeCad. Cada pieza es un **Cuerpo** construido a partir de un **boceto**, mediante extrusión

Estos bocetos los vamos a crear "Calcando** el dibujo que ya tenemos en **Inkscape**. No hace falta calcarlo exactamente, lo usamos como aproximación. Usaremos el **plano xy** para el diseño de las piezas. **El origen** de coordenadas lo situamos en **la articulación**. Esto nos simplificará las operaciones y nos ahorrará trabajo (ya que la articulación es el punto común a ambas piezas)

#### Importando imágenes 2D en FreeCAD

Lo primero es importar la imagen **SVG** en Freecad. Creamos un documento nuevo y le damos a la opción del menú **File/Import**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-24-sintesis-3D-01.png)  

Seleccionamos el fichero con la **imagen SVG** a utilizar y pinhchamos en **Open**. En mi caso voy a utilizar esta: [pinza-simple-diseno-23-sintesis-piezas2D.svg](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-23-sintesis-piezas2D.svg)  

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-24-sintesis-3D-02.png)  

Nos aparece una ventana indicando que seleccionemos como queremos abrir el fichero, como **imagen** o como **geometría**. En nuestro caso **lo queremos como imagen**, así que seleccionamos la primera opción y pinchamos en **Open**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-24-sintesis-3D-03.png)  

La imagen se nos mete en la **escena 3D**, en el **plano xy**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-24-sintesis-3D-04.png)  

Cambiamos a la **vista superior** para ver la imagen de frente

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-24-sintesis-3D-05.png)  

Ahora vamos a **calibrar** la imagen para que se corresponda con medidas reales. Hacemos doble click en el nombre de la imagen, en el **árbol de operaciones** y luego pinchamos en **Calibrate** en la ventana nueva que aparece en **tareas**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-24-sintesis-3D-06.png)  

El cursor nos cambia. Ahora hay que pinchamar en ambos extremos de la cota de 60mm. En esta imagen en pinchando en una línea paralela para que se vea lo que aparece. Nos aparece la distancia actual

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-25-sintesis-3D-07.png)  

Al hacer el segundo click nos pide que introduzcamos la **distancia** real de la cota que hemos definido. En nuestro caso escribimos **60** y le damos al **Enter**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-26-sintesis-3D-08.png)  

Ya tenemos la **imagen calibrada**. Mostramos los ejes para ver **el origen de coordenadas** de Freecad (View/toggle cross axis). Ahora ponemos **la transparencia al 30%** y situamos el punto negro de la articulación en el **origen** de Freecad mediante las opciones **X distance** e **Y distance**. Por último pinchamos en **OK** para cerrar la ventana de tareas de la imagen

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-27-sintesis-3D-09.png)  

#### Boceto del pulgar

Empezamos modelando el **dedo gordo**. Creamos un **cuerpo** nuevo, y lo llamamos **Dedo-gordo**. Creamos un **boceto nuevo**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-28-sintesis-3D-10.png)  

Lo creamos hasta que esté totalmente restringido. El dibujo de Inkscape es orientativo. Ahora en el boceto ponemos medidas exactas

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-29-sintesis-3D-11.png) 

Cerramos el boceto, y le damos un nombre

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-30-sintesis-3D-12.png)  

#### Pulgar: Version 1

Extruimos el boceto del pulgar **6mm** y ya tenemos la **version 1** del **dedo gordo**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-31-sintesis-3D-13.png)  

Esta pieza no será la definitiva, como veremos más adelante. De momento seguimos diseñando

#### Dedo índice: Versión 1

Ahora creamos el **dedo índice** de manera similar. Creamos el cuerpo y añadimos un boceto. Lo dejamos **totalmente restringido**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-32-sintesis-3D-14.png)  

Cerramos y lo extruimos 

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-33-sintesis-3D-15.png)  

#### Pinza versión 1

Ya podemos crear la **primera versión de la pinza**, uniendo ambas piezas. Hacemos un **primer ensamblaje**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-34-sintesis-3D-16.png)  

Parace que está todo bien... PERO hay una pieza sobre otra. Si miramos la pinza de perfil vemos que el **índice** no se apoya contra el **pulgar**. Están en paralelo

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-35-sintesis-3D-17.png)  

#### Pinza Versión 2

Hay que volver a la **mesa de diseño**, y modicar las piezas para lograr que el índice y el pulgar se apoyen uno sobre otro

Una solución es añadir un **rebaje** en la parte del eje a cada una de las piezas, para que una encaje sobre la otra. En el cuerpo del dedo gordo añadimos un boceto para hacer este rebaje. Nos basta con colocar un **cuadrado tangente a la circunferencia** que delimita la articulación

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-36-sintesis-3D-18.png)  

Este boceto se lo restamos (pocket) a la pieza actual. Aprovechamos para cambiar el color para resaltar la pieza. Así nos queda:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-37-sintesis-3D-19.png)  

Hacemos lo mismo con el **dedo índice** pero con el rebaje hacia el lado contrario:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-38-sintesis-3D-20.png)  

Ya tenemos las dos nuevas piezas: **Versión 2**

#### Ensamblaje

Hacemos el **ensamblaje** para comprobar el funcionamiento de las piezas versión 2

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-39-sintesis-3D-21.png)  

Ahora el índice está justo encima del dedo gordo. En esta **animación** lo vemos. Para que se aprecie mejor que están perfectamente alineados, hacemos que el índice **atraviese** el dedo gordo

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-40-sintesis-3D-22.gif)  

Por último mejoramos el ensamble para que se parezca lo más posible al final, y que **se pueda construir**. Hay que añadir un **tornillo** que haga de eje y una **tuerca autoblocante** de tope. Además añadimos una **moneda de 1€** para apreciar la escala

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-40-sintesis-3D-22.png)  

En el ensamblaje añadimos **límites** a la articulación, para que el índice no atraviese el pulgar. Lo vemos en esta **animación**:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-41-sintesis-3D-23.gif)  

## Construcción de la pinza simple

Para construir esta pinza necesitamos una **lista del material** y **los planos**

### Lista de material

En este **ensamble** se han colocado todas las piezas sobre el **plano xy** para verlas. Son las que necesitamos para construir la pinza

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-41-ensamble-piezas.png) 

### Planos del Pulgar

Y por último **los planos** de las piezas, para tener recopilados todos los detalles de las piezas

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-42-plano-dedo-gordo.svg)  

### Planos del índice

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/pinza-simple-diseno-43-plano-dedo-indice.svg)  

# Estudiando el modelo alámbrico

🚧 TODO 🚧

* Análisis cualitativo usando el Sketches de FreeCAD
* Barra fija
* Sólido rígido en 2D --> 3gdl
* Sólido no rígitod (chicle) --> 4gdl
* Pasar de barra chiche a rígida (sólida, 30mm de longitud)
* Fijar posicion a origen --> 1 gdl
* Restricción horizontal --> 0 gdl. Totalmente restringida
* Dedo gordo -> L
* Dedo índice 
* Modelo alámbrico geométrico --> Forma de "dedo", con falanges

# Garra simple activa

🚧 TODO 🚧

* La articulación tiene que estar actuada (no pasiva)
* ¿Cómo la actuamos?
* Una forma muy sencilla es usando Servos

## Servos

* Ejemplo 9: Mini-servo
* Reto: Pinza simple con servo

(DEBUG)  

TODO

* Añadir servo
    
# ¡A practicar!

* A diseñar sólo se aprende diseñando...
* La herramienta no hace al ingeniero...Lo que te hace diseñar mejor es ¡PENSAR!

## Reto 1: Diseña tu pinza simple pasiva
  * ¿Serás capaz de diseñar la pinza basada en tu mano?. El reto se consigue si el diseño es fabricable (CAD, ensamblaje y planos)
  * Si quieres diseñar otra pinza sencilla, pero inspirada en otro mecanismo que no sea la mano, ¡Adelante! Da rienda suelta a tu imaginación!. ¡Lo importante es practicar!

## Reto 2: Diseña tu pinza simple activa
* Modifica el diseño del reto 1 para añadir un servo

-----

* Foto del escarabajo Lucanus cervus, By Didier Descouens - Own work, CC BY-SA 4.0, https://commons.wikimedia.org/w/index.php?curid=25239625  
* Foto de la langosta americada. De OAR/National Undersea Research Program (NURP). - NOAA Photo Library: nur01521, Dominio público, https://commons.wikimedia.org/w/index.php?curid=17967759  
* Animación de la mecánica de la queda de los artrópodos. By Junnn11 - Own work, CC BY-SA 4.0, https://commons.wikimedia.org/w/index.php?curid=116808085
* Foto de cangrejo: De Patrick Verdier, Free On Line Photos - Photo: http://www.folp.free.fr/Open.php?getTabSigIdeImg=1862&getModeGrdFormat=1Description: http://www.folp.free.fr/AddComment.php?getTabComIdeImg=1862, Copyrighted free use, https://commons.wikimedia.org/w/index.php?curid=5635134  
* Cocodrilos del Nilo. De Dewet - Trabajo propio, CC BY-SA 2.0, https://commons.wikimedia.org/w/index.php?curid=66978


