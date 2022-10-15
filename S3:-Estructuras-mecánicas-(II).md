![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/Portada/Portada.png)  

# Sesión 3: Estructuras mecánicas (II)

* **Tiempo**: 2h 
* **Fecha**: Lunes, 18 de Octubre de 2021
* **Objetivos de la sesión**:
  * Entender el funcionamiento de estructuras simples
  * Aprender técnicas de implementación de estructuras

## Contenido

* [Introducción](#introducci%C3%B3n) 
* [Pinzas simples](#pinzas-simples)  
  * [Análisis previos](#an%C3%A1lisis-previo)  
  * [Diseño de las piezas en 2D](#dise%C3%B1o-de-las-piezas-en-2d)  
  * [Diseño 3D de una pinza simple pasiva](#dise%C3%B1o-3d-de-una-pinza-simple-pasiva)  
  * [Modelo Alámbrico](#modelo-al%C3%A1mbrico)  
* [Pinzas simples simétricas](#pinzas-simples-sim%C3%A9tricas)  
  * [Modelo Alámbrico](#modelo-al%C3%A1mbrico-1)  
  * [Implementación](#implementaci%C3%B3n)  
  * [Ejemplos de pinzas simples simétricas](#ejemplos-de-pinzas-simples-sim%C3%A9tricas)  
    * [Printbot Beetle](#prinbot-beetle)  
    * [Ultimate Gripper](#ultimate-gripper)
* [Mecanismo del paralelogramo](#mecanismo-del-paralelogramo)  
  * [Modelo alámbrico](#modelo-al%C3%A1mbrico-2)
  * [Implementación del mecanismo del paralelogramo](#implementaci%C3%B3n-del-mecanismo-del-paralelogramo)  
* [Pinza paralela](#pinza-paralela)  
  * [Modelo alámbrico](#modelo-al%C3%A1mbrico-3)
  * [Implementación](#implementaci%C3%B3n-1)  
  * [Ejemplos de pinzas paralelas](#ejemplos-de-pinzas-paralelas)  
    * [Pinza porta-acreditaciones](#pinza-porta-acreditaciones)  
    * [Pinza paralela con servo](#pinza-paralela-con-servo)  
* [El robot MeArm](#el-robot-mearm)  
  * [Principios de diseño](#principios-de-dise%C3%B1o)  
  * [Modelo Alámbrico](#modelo-al%C3%A1mbrico-4)  
    * [Paralelogramo 1: Balancín del codo](#paralelogramo-1-balanc%C3%ADn-del-codo)  
    * [Paralelogramo 2: Inclinación del brazo](#paralelogramo-2-inclinaci%C3%B3n-del-brazo)  
    * [Paralelogramo 3: Antebrazo](#paralelogramo-3-antebrazo)  
* [Tiempo de Proyecto](#tiempo-de-proyecto)
* [¡A practicar!](#a-practicar)  
  * [Reto 1: Diseña tu pinza pasiva](#reto-1-dise%C3%B1a-tu-pinza-simple-pasiva)  
  * [Reto 2: Diseña la estructura de 3 paralelogramos pasiva del MeArm](#reto-2-dise%C3%B1a-la-estructura-de-3-paralelogramos-pasiva-del-mearm)
* [Autor](#autor)  
* [Licencia](#licencia)
* [Créditos](#cr%C3%A9ditos)
* [Enlaces](#enlaces)

## Introducción

Veremos algunas **estructuras sencillas** que nos permitirán **implementar** nuestras **propias pinzas**. Además de entender el **funcionamiento** y los **mecanismos implicados**, haremos hincapié en las **técnicas de diseño**. ¿Qué pasos tednría que seguir para implementar mi propia pinza?

## Pinzas simples

Vamos a estudiar el **mecanismo** de una **pinza mecánica simple**. Para estudiarlo de una **forma práctica**, y tener **intuición** sobre su cinemática, usaremos el **banco de trabajo Sketcher** de Freecad, que nos permite añadir y quitar restricciones a los diseños, para entender su cinemática

### Análisis previo

Las pinzas mecánicas más simples son las formadas por **2 dedos** que se abren y cierran, permitiendo agarrar objetos por presión. Iniciamos este estudio observando una de **nuestras manos**. Apoyamos el **dedo pulgar** sobre una mesa y movemos el **dedo índice** hacia el pulgar, generando un movimiento de pinza

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-01.gif)

La pinza tiene **una articulación** que hace que los dedos se mueven relativamente, cambiando su ángulo para abrise o cerrarse. En este ejemplo de mano, **uno de los dedos**, el pulgar, está **quieto**, y el que se mueve es el **índice**

Sacando dos fotos de mano, una abierta y otra cerrada y utilizando la **técnica de calcar** con Inkscape, sacamos un dibujo en el que se ven las dos posiciones

([pinza-simple-02.svg](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-02.svg))  

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-03.png)

Que ahora también podemos animar, para comprobar su funcionamiento

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-04.gif)

Desde el **dibujo vectorial** localizamos los puntos importantes: el **centro de rotación** del dedo, los **extremos**, las **anchuras**... El centro de rotación lo podemos localizar tirando líneas rectas longitudinales por la primera falange para ambos dedos, el abierto y el cerrado. El **punto de corte** nos determina el punto de rotación. Ahí es donde estará nuestra **articulación**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-06.png)

### Diseño de las piezas en 2D

A partir de toda esta información, creamos las dos piezas, una para cada dedo, unidas por la articulación 

([pinza-simple-05.svg](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-05.svg))  
![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-07.png)

Tomamos medidas en la **mano real** para tener una aproximación de la distancia del dedo fijo. En mi caso son unos **60mm** aprox. **Escalamos el dibujo** para tenerlo en la escala correcta

([pinza-simple-07.svg](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-07.svg))  
![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-08.png)

Cada uno de los dedos es un **eslabón** de la cadena cinemática, y están atravesados por un **eje perpendicular** en el punto de la articulación. En este eje bien el eslabón del dedo fijo o bien el móvil se pueden poner uno encima del otro (las dos opciones son válidas)

### Diseño 3D de una pinza simple pasiva

Nuestro **crosquis** hecho en Inkscape lo importamos en **Freecad**, **extruimos** las piezas para darles un **grosor**, hacemos los **taladros del eje** y los **retoques** necesarios para que sea un diseño válido en 3D. Finalmente implementamos la **articulacion pasiva** con un **tornillo M3x12** y una **tuerca autoblocante** (Pero podríamos usar cualquier de las implementaciones que vimos para las articulaciones pasivas). Como es un diseño sencillo, se ha realizado mediante **geometría constructiva**

([Pinza-simple.FCStd](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/3D/Pinza-simple.FCStd))  
([pinza-simple-09.svg](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-09.svg))
![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-09.png)

En esta figura se muestra la pinza sosteniendo una **monea de un euro**, a escala, para apreciar su tamaño

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-11.png)

### Modelo Alámbrico

Vamos a **simplificar el diseño** para quedarnos sólo con los **puntos de interes**, y unirlos mediante líneas de longitud fija (barras muy finas). El dedo fijo es un eslabón en forma de L. Usamos **dos barras** que forman un **ángulo recto** y cuya base está **anclada al eje x**. En el punto de articulación tenemos 3 barras de diferentes longitudes y con un ángulo fijo de unión entre ellas

Utilizamos las siguientes **restricciones**:

* **Restricción de longitud** para dotar a cada barra de una **longitud fija**
* **Restricciones de ángulo** para establecer los ángulos fijos entre las barras de cada dedo
* **Restricciones de pertenencia a eje** para fijar el eslabón 1 (dedo pulgar) al sistema de referencia

**Ocultamos las resticciones** para ver mejor el modelo alámbrico. Tiene sólo **1 GDL**

([Pinza-simple-sim-alambrico.FCStd](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/3D/Pinza-simple-sim-alambrico.FCStd))
![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-alambrico-1.png)  

En realidad, dado que el eslabón móvil es un **sólido rigido**, nos da igual que esté compuesto de tres segmentos. Podemos **simplificando** usando una **única barra** que vaya desde la articulación hasta su extremo final, y longitud fija. Ocultamos el diseño de la pinza original

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-alambrico-2.png)

En esta animación lo vemos en movimiento. Su comportamiento es el mismo que estudiamos para las articulaciones

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/Pinza-simple-alambrico-3.gif)  

## Pinzas simples simétricas

En las pinzas simples simétricas, los dos dedos se mueven **simultáneamente**. Rotan hacia el interior al cerrarse y hacia el exterior al abrirse. Cuando se cierran ambos dedos se tocan en su **eje de simetría**

### Modelo alámbrico

Comenzamos por su modelo alámbrico. Está formado por una **barra fijada al suelo**, por cuyo punto medio atraviesa el **eje de simetría** vertical de la pinza. Hay **dos dedos** constituidos por **dos barras iguales** (misma longitud) que están unidas al segmento base por **dos articulaciones**, que permiten sus rotaciones

Las **restricciones** que aplicamos son las siguientes:

* **Restricciones de longitud fija**, para cada una de las barras
* **Restricción de igualdad** entre los dedos (ambos dedos tienen la misma longitud)
* **Restricción de simetría** sobre el eje y para la barra fija
* **Restricción de coincidencia** de un punto de la barra fija al eje x para fijarla (y que no se mueva)

Con esto obtenemos un pinza con 2 grados de libertad. Para modelar a la pinza simétrica debemos eliminar un grado más. Hay que añadir una restricción adicional para imponer la simetría entre ambos dedos: Usamos otra **restricción de simetría**

Ahora nos queda una **cadena cinemática** que tiene sólo **1 GDL**, pero tiene **2 articulaciones**

([Pinza-simple-sim-alambrico.FCStd](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/3D/Pinza-simple-sim-alambrico.FCStd))
![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-alambrico-3.png)

En esta **animación** vemos su movimiento

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-sim-alambrico-1.gif)

### Implementación

Implementaremos una **pinza simétrica pasiva**. Necesitamos **2 articulaciones pasivas** y un **mecanismo** que nos permita **imponer la restricción de simetría**, logrando que el movimiento de un dedo **obligue** al otro a moverse en **sentido contrario** y vice-versa. ¿Cómo lo hacemos?

¡Exacto! ¡CON ENGRANAJES!. Los engranajes tienen la propiedad de **transmitir la potencia mecánica** de un sistema a otro. Además, dos engranajes consecutivos **giran en sentidos opuestos**

Si colocamos dos engranajes **con el mismo número de dientes** y el **mismo módulo** (Es decir, dos engranajes IGUALES), uno a continuación del otro, conseguimos un sistema de transmisión que impone esta **restrición de simetría**

([Pinza-simple-sim-alambrico.FCStd](([Pinza-simple-sim-alambrico.FCStd](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/3D/Pinza-simple-sim-alambrico.FCStd))))  
([pinza-simple-sim-01.svg](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-sim-01.svg))  
![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-sim-01.png)

Si cada engranaje lo unimos a un **eslabón**, conseguimos que tengan un movimiento simétrico, de apertura y cierre, similar al del model alámbrico.

([Pinza-simple-sim-alambrico.FCStd](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/3D/Pinza-simple-sim-alambrico.FCStd))  
([pinza-simple-sim-02.svg](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-sim-02.svg))  
![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-sim-02.png)  

La **estructura básica** se construye a partir de los **dos eslabones engranados** (eslabones 1 y 3) que rotan alrededor de una **base fija** (eslabón 2). Se utilizan dos tornillos con **tuercas autoblocantes** para la implementación de las articulaciones pasivas
  
![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-sim-03.png)

Sobre esta **estructura básica** se construye la **pinza final**, añadiendo los forma que se quiera a cada uno de los eslabones

([Pinza-simple-simetrica-ejemplo-1.FCStd](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/3D/Pinza-simple-simetrica-ejemplo-1.FCStd))  
![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-sim-04.png)
  
### Ejemplos de pinzas simples simétricas

#### Prinbot Beetle

El [printBot Beetle](http://diwo.bq.com/montaje-del-printbot-beetle/) es un **robot educativo libre** comercializado en 2015 por la empresa BQ ([Printbot beetle en Github](https://github.com/bq/printbots/tree/master/Beetle))

([Printbot-Beetle.fcstd](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/3D/Printbot-Beetle.fcstd))
![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/printbot-beetle-01.png)  

En su **parte frontal** tiene una **pinza simple simétrica**, con forma de insecto. Está formada por **3 piezas impresas** y un microservo Emax ES08A

([Pinza-simple-sim-beetle.FCStd](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/3D/Pinza-simple-sim-beetle.FCStd))
![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/printbot-beetle-02.png)

El **servo** está amarrado al **eslabón base** (pieza naranja) mediante **dos tornillos roscados** en el plástico. En el interior hay una **tuerca antiblocante** empotrada, para usarse de **tope** para el eje del **eslabón 1**, implementado mediante un **tornillo**. La otra articulación es **activa**, movida por el servo. La **corana del servo** está atornillada al **eslabón 3** (y al propio eje del servo)

Al activar el servo se mueve el eslabón 3 (dedo derecho de la pinza) y este movimiento se transmite mediante el engranaje a la pinza izquierda, lográndose el **movimiento simétrico**

Esta es una **animación** del movimiento de la pinza:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/printbot-beetle-03.gif)

### Ultimate Gripper

La [Ultimage gripper](https://github.com/bqlabs/mechatronics/tree/master/grippers/ultimate_gripper) es una garra diseñada por [Javier Isabel](https://github.com/JavierIH) para usarla en **robots humanoides**

([ultimate_gripper.fcstd](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/3D/ultimate_gripper.fcstd))  
![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/ultimate-gripper-02.png)

Es un diseño **muy compacto**. Está formado por **3 piezas**: Dedo izquierdo, dedo derecho y base. El servo que usa es un **Futaba 3003** o compatible, y utiliza 3 **rodamientos tipo 603**

En esta **animación** se puede ver la garra en acción

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/Tutorial-10/robots-servos-06.gif)

En esta figura se muestra el **despiece**, con todos sus elementos para construirla. Tiene un sistema de **doble eje**. Utiliza **rodamientos &03** para los 3 ejes de las **articulaciones pasivas**, y 3 tuercas que actúan de topes. Los tres ejes están implementados con 3 tornillos M3x12

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/ultimate-gripper-03.png)


## Mecanismo del paralelogramo

El mecanismo del **paralelogramo articulado** está formado por **4 varillas rígidas** en disposición de paralelogramo, donde las **varillas opuestas** tienen la **misma longitud**. Este mecanismo impone la **restricción** de **mantener este paralelismo** en todo momento. Esto nos permitirá construir pinzas en las que se mantiene siempre el paralelislo entre sus dedos, para **aumentar la superfice de agarre**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/paralelogramo-01.png)

Este mecanismo tiene **4 articulaciones**. Cuando una de las barras está fijada, el **número de grados de libertad** de esta cadena cinemática cerrada es de **1**

### Modelo alámbrico

Vamos a **estudiar** esta estructura desde un punto de vista **práctico**, simulándola con el **sketcher** de FreeCAD. Para construir un paralelogramo alámbrico utlizamos la herramienta de la **multilínea** para crear **4 segmentos** con **4 restricciones de coincidencia** en sus puntos. Con esto tenemos un elemento con **8 GDL**. Aplicamos las siguientes **restricciones**:

* **Restricción de paralelismo** entre los segmentos opuestos
* **Restricción de longitud** para fijar el tamaño de las barras
* **Restricciones de pertenencia al eje x** para fijar la orientación de la barra inferior
* **Restricción de longitud horizontal** para fijar la posición de uno de los puntos de la barra inferior

Nuestra estructura tiene ahora **1 GDL**

([paralelogramo-01.FCStd](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/3D/paralelogramo-01.FCStd))
![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/paralelogramo-02.png)

Al mover una de las barras observamos que **los lados opuestos** mantienen en todo momento la **propiedad de ser paralelos**. Y como la barra inferior se ha **fijado** al eje x (que es horizontal), la **barra superior siempre queda horizontal**. Da igual cómo lo movamos. La parte superior siempre estará horizontal

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/paralelogramo-01.gif)

Si ahora **fijamos la barra inferior** a otro ángulo, como por ejemplo **30 grados con la horizontal** (o 150 grados medido desde el otro lado), esta propiedad se seguirá cumpliendo, y **la barra superior** también **formará SIEMPRE un ángulo de -30 grados** con la horizontal

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/paralelogramo-03.png)

Esto lo vemos mejor en la **animación**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/paralelogramo-02.gif)

Si ahora conectásemos una pieza a la barra superior fijada a un **ángulo de 120 grados** (30 + 90), quedará en posicion vertical SIEMPRE. **¡Tenemos un dedo de una pinza que se abre y cierra paralelamente al eje vertical!**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/paralelogramo-03.gif)

### Implementación del mecanismo del paralelogramo

Vamos a **construir** una estructura que implemente el último **modelo alámbrico** del paralelogramo. Necesitamos en total **4 piezas**. Una para la **base**, dos iguales para las **barras** y una última para el **extremo del dedo**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/paralelogramo-04.png)

Para las **4 articulaciones** pasivas utilizamos **4 tornillos** con sus **tuercas autoblocantes**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/paralelogramo-05.png)

En las implementaciones, las 4 barras NO están en el mismo plano, sino en **planos paralelos**

## Pinza paralela

Las pinzas simples sólo tienen **dos puntos** de contacto con los objetos, lo que dificulta su agarre. Esto lo vemos en el modelo alámbrico. En esta figura se muestra el modelo de una **pinza simple simétrica** agarrando dos objetos

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-paralela-01.png)

Aunque se cambie el tamaño del objeto, sigue habiendo dos puntos de agarre. La manera de **mejorar el agarre** es logrando que haya una **superficie de contacto**, en vez de dos puntos. Esto lo podríamos lograr acoplando a la pinza una **pieza** que permita arragar un **objeto específico**, pero si ahora intentamos agarrar otro de diferente tamaño, seguiremos teniendo **sólo dos puntos de contacto**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-paralela-02.png)

El **objeto 1** se agarra correctamente, mediante una superficie de contacto, porque la pieza se ha hecho para agarrar objetos de ese tamaño, pero si lo intentamos con objetos los objetos 2 y 3 sólo habrá dos puntos de contacto

Esto lo solucionamos utilizando una **pinza paralela**

### Modelo alámbrico

La pinza paralela se compone de **dos mecanismos de paralelogramo**, uno para cada dedo, a los que se les impone la **restricción de simetría**

([pinza-paralela-01.FCStd](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/3D/pinza-paralela-01.FCStd))  
![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-paralela-03.png)

En esta **animación** vemos el funcionamiento. Los **segmentos azules** están siempre en posición vertical, porque forman un **ángulo fijo** con el segmento superior del dedo. Este segmento es paralelo a su opuesto, que está fijado a la base

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-paralela-04.gif)

Por tanto, al mover los dedos, la verticalid se mantiene, y esto permite que siempre haya una **superficie de agarre** para cualquier pieza rectangular

En este modelo vemos que la pinza paralela tiene **8 articulaciones** y **1 GDL**

### Implementación

Los mecanismos de los paralelogramos los implementamos igual que en la sección anterior. Pero ahora una de las barras de cada dedo contiene un **engranaje** para transmitir el movimiento al otro dedo e **imponer la restricción de simetría**

([pinza-paralela-01.FCStd](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/3D/pinza-paralela-01.FCStd))  
![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-paralela-04.png)

### Ejemplos de pinzas paralelas

Veremos dos ejemplos de pinzas paralelas, una **pasiva** y otra **activa** (con un servo)

### Pinza porta-acreditaciones

Esta es una **pinza paralela pasiva** que diseñe para llevar **acreditaciones**: [Pinza porta-acreditaciones](https://github.com/Obijuan/3D-parts/wiki/Pinza-rob%C3%B3tica-porta-acreditaciones)

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-paralela-05.png)

Es una pinza **imprimible** en 3D. Las piezas azules son imprimibles. Los dos paralelogramos de los dedos están sobre la base de la pinza. En esta figura se muestra el **despiece** y el **ensamblaje**

([Pinza-portaacreditaciones.FCStd](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/3D/Pinza-portaacreditaciones.FCStd))  
![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-paralela-06.png)

La **acreditación** se sostiene mediante **presión**. En la parte posterior hay dos enganches para una **goma**, que es la que ejerce fuerza para sostener la tarjeta identificativa. En la base de la pinza hay una endidura por la que se pone la cuerda para colgar la pinza al cuello

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-paralela-07.png)

En la figura de la derecha se muestran las piezas que hay que imprimir para la **construcción de la pieza**, y en la derecha hay una foto con **todos los componentes necesarios**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-paralela-08.png)

### Pinza paralela con Servo

Esta es una [Pinza paralela](http://www.iearobotics.com/wiki/index.php?title=Freecad:_Pinza_mecanica) similar a la anterior, pero que se ha modificado para incluir un **servo** que controla el **agarre**

([pinza-paralela-servo.fcstd](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/3D/pinza-paralela-servo.fcstd))
![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-paralela-servo-01.png)

En esta **animación** se muestra su funcionamiento

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-paralela-servo-02.gif)

En esta figura se puede ver la pinza ensamblada y el despiece (sólo la parte relacionada con el servo)

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-paralela-servo-02.png)

## El robot Mearm

El [Robot MeArm](https://www.thingiverse.com/thing:360108) en un **brazo robotizado** educativo, que tiene una **pinza simple** como **manipulador**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-01.png)

Tiene un total de **4 GDL**: rotación en plano xy, hombro adelante/atrás, antebrazo arriba/abajo y pinza simple (abrir/cerrar). Hay muchas empresas que fabrican su propia versión de este robot. En este **vídeo** se muestra el kit de Keyestudio en movimiento:

[![Click to see the youtube video](http://img.youtube.com/vi/iipCZD50jjI/0.jpg)](https://www.youtube.com/watch?v=iipCZD50jjI)

Este es **otro vídeo** de otra empresa que comercializa otra versión del MeArm:

[![Click to see the youtube video](http://img.youtube.com/vi/bYcbU8aQ2Js/0.jpg)](https://www.youtube.com/watch?v=bYcbU8aQ2Js)

Esta es la versión creada por [Antonio Gómez](https://github.com/agomezgar), en **FreeCAD** (usando geometría constructiva). Toda la información está disponible en su [repositorio de github](https://github.com/agomezgar/BrazoRobot)

([MeArm.FCStd](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/3D/MeArm.FCStd))  
![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-02.png)

### Principios de diseño

En las **estrucutras típicas** de brazos robotizados la **articulación del codo** es **activa**. Esto implica que el actuador está situado en el propio codo. El **servo del hombro** tiene que soportar el peso del elemento agarrado por el extremo final, así como el del propio codo

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-03.png)

Un **principio de diseño** de este robot es utilizar **micro-servos**, que son muy baratos y permiten que el brazo sea de un tamaño pequeño. Pero tiene como inconveniente que tienen **poco par**. Para solucionarlo y reducir el peso, el **servo que actúa el codo** se ha **trasladado** a **la base**. El movimiento de la articulación de la base se transmite al codo a través de un **mecanismo de paralelogramo**

El otro **principio de diseño** es el de **mantener la pinza paralela** en todo momento al **plano xy** (suelo). Esto **facilita** mucho el **agarra de objetos** situados en el **suelo**, para transladarlos de un lugar a otro

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-04.png)

**Resumiento**: el brazo robotizado debe cumplir lo siguiente:

* **Principio de diseño 1**: Servo del codo en la base, para reducir peso
* **Principio de diseño 2**: Pinza paralela al suelo

Para lograrlo hay que utilizar **tres mecanismos de paralelogramo**, que estudiaremos a continuación

### Modelo Alámbrico

El modelo alámbrico completo se muestra en esta animación

En esta **animación** del **modelo alámbrico** se muestra el **movimiento del robot** en el **plano ZX**

([MeArm.FCStd](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/3D/MeArm.FCStd))

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-05.gif)  

La pinza siempre está **paralela** al suelo y hay sólo **dos articulaciones activas** situadas en la **base**, en planos paralelos al zx. El número de **grados de libertad** es de **dos**

En este **mecanismos** vemos que hay en total **3 palalelogramos**:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-05.png)

### Paralelogramo 1: Balancín del codo

Para entender el funcionamiento de esta estructura mecánica vamos a ir recontroyendo uno a uno todos sus mecanismos. Partimos de una **barra fija** de longitud **L1** que hace las veces de brazo, y que está inclinada un cierto ángulo sobre el eje z. Sobre esta barra situamos otra, de longitud fija, que está apoyada sobre el extremo de la primera. La **distancia** entre su punto izquierdo y el punto de apoyo es **L2**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-06.png)

Esta es una estructura de **balancín**, que tiene un grado de libertad

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-06.gif)

Queremos que el actuador esté situado en la base (en el origen). Utilizamos un **paralelogramo** con barras de longitudes **L1** y **L2**. Ahora es el ángulo del segmento corto inferior (de longitud L2) el que determina la orientación del antebrazo

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-07.png)

En esta **animación** lo vemos en funcionamiento

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-07.gif)

### Paralelogramo 2: Inclinación del brazo

Utilizamos un **segundo paralelogramo** para mover el brazo. Partimos de una **barra fija de longitud L1** (el brazo), pero ahora esta barra es **móvil** y se puede inclinar hacia adelante y hacia atrás

En la base situamos una **barra de longitud L3**, fijada a un determinado ángulo con respecto al eje x (no se mueve). A partir de estas dos barra de longitudes L1 y L3 costruimos el paralelogramo

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-08.png)

Lo que se consigue con esta estructura es que el **brazo** se pueda **inclinar**, y que la **barra superior** se mueva **manteniendo siempre la misma orientación**. Esta orientación es la que está fijada por la **barra inferior** de **longitud L3**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-08.gif)

Como la barra superior **siempre tiene la misma orientacion**, podemos conectar otras barras con ángulos fijos y estas tampoco variarán su orientación al moverse. Esto nos permitiría añadir una **pinza** que **siempre se mantiene paralela al suelo**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-09.png)

En esta **animación** vemos el funcionamiento:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-09.gif)

### Paralelogramo 3: Antebrazo

La misión del paralelogramo 3 es llevar la pinza al extremo del robot (la muñeca), en vez de estar en el codo. A patir del ejemplo anterior, añadimos un segundo paralelogramo (en azul en la figura) y al final colocamos la pinza. Este sistema tiene dos grados de libertad

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-10.png)

Si ahora **movemos la pinza** comprobamos que lo hace **manteniendo** siempre **la misma orientación**, pero ahora está situada en el extremo

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-10.gif)

El motivo por el que la pinza (segmento E) está siempre paralelo al suelo es el siguiente. Partimos del **segmento A** (de longitud L3). Este segmento está fijado, por lo que su orientación siempre es la misma. Por las propiedades del paralelogramo 2, el **segmento B** tiene siempre una orientación fija.  El **segmento C** está acoplado al **B**, con un **ángulo fijo**. Por tanto, el segmento C siempre mantiene su misma orientación al moverse

Por las propiedades del **paralelogramo 3**, el **segmento D** siempre es paralelo al segmento C, por tanto, su orientación tampoco cambiar. El **segmento E** tiene un ángulo fijo con el D, manteniendo también siempre su orientación 

### Composición final

La **estructura final** se obtiene mediante la **superposición** de estos **tres paralelogramos**, cada uno en **un plano paralelo**. Primero superponemos los dos primeros. Los dos **servos** están en el origen, en planos paralelos. El paralelogramo 1 se ha dibujado en azul. Es el que mueve el antebrazo arriba y abajo. El  paralelogramo 2 es el blanco, y es el que mueve el brazo adelante/atrás

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-11.png)

En esta **animación** vemos los **dos movimientos** independientes:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-11.gif)

Ahora añadimos el **paralelogramo 3** que permite colocar la pinza en el extermo haciendo se siempre esté paralela al suelo

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-12.png)

En esta **animación** se muestra el funcionamiento

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/mearm-12.gif)

## Tiempo de proyecto

Tiempo tutelado para que sigas avanzando con tu proyecto, tu bitácora o para realizar los RETOS planteados en las sesiones

## ¡A Practicar!

### Reto 1: Diseña tu pinza simple pasiva

Utilizando la misma metodología de diseño empleada en el apartado [Pinzas simples](#pinzas-simples), diseña tu propia pinza simple pasiva. Además de practicar tus habilidades para diseño mecánico, mejorarás manejo de las herramientas de diseño 2D (Inkscape) y 3D (FreeCAD)

Sigue estos pasos:

1. Haz **dos fotos** de tu mano con los dedos índice y pulgar en las posiciones de **cerrado** y **abierto**
2. Usando la **técnica de calcar**, dibuja en formato vectorial la mano en ambas posiciones, en capas separadas
3. Obtén los puntos principales: centro de rotación,  extremos de los dedos y límites del dibujo en general
4. A partir de los puntos principales haz un boceto de las piezas que formarán tu pinza
5. Elige una medida de referencia en el sisema real (mano) y aplícala en tu diseño. Haz un escalado para que el dibujo esté a tamaño real
6. Importa las piezas (svg) en Freecad y extrúyelas para darles volúmen
7. Usando **geometría constructiva** crea las piezas para tener el ensamblaje de la pinza real, que se pueda construir
8. Haz un despiece para dejarlo documentado

### Reto 2: Diseña la estructura de 3 paralelogramos pasiva, del MeArm

Este es un **reto complicado**, que si consigues superar, sin duda demostrará que tienes un **nivel alto** en el manejo de las **herramientas de diseño** y en la habilidad para entender y diseñar estructuras mecánicas

1. Parte del modelo alámbrico del robot MeArm. Recuerda que tiene 2 Grados de Libertad
2. Dibuja en 2D las piezas necesarias para su implementación
3. Pása las piezas a 3D y añade las modificaciones necesarias para que funcione el mecanismo
4. Haz un ensamblaje en 3D para ver el diseño final
5. Haz un despiece para mostrar cómo se construye y qué piezas se necesitan

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Créditos

* TODO

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)