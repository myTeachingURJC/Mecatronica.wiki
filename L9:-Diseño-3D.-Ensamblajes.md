![]()

🚧 ¡Sesión en construción! 🚧

# Sesión Laboratorio 9

* **Tiempo**: 2h
* **Objetivos de la sesión**: 
  * Aprender a crear ensamblajes sencillos con FreeCAD
  * ¡Practicar!

# Contenido 

* [Introducción](#introducci%C3%B3n) 
* [Ensamblaje de ejemplo: Pala de una excavadora](#ensamblaje-de-ejemplo-pala-de-una-excavadora)  
  * [Cargando el ejemplo](#cargando-el-ejemplo)  
  * [Banco de trabajo Assembly](#banco-de-trabajo-assembly)  
  * [Moviendo el Eje 1: Rotación de la pala](#moviendo-el-eje-1-rotaci%C3%B3n-de-la-pala)  
  * [Moviendo el Eje 2: Hombro del brazo](#moviendo-el-eje-2-hombro-del-brazo)  
  * [Moviendo el Eje 3: Codo](#moviendo-el-eje-3-codo)  
  * [Moviendo el Eje 4: Muñeca](#moviendo-el-eje-4-mu%C3%B1eca)  
  * [Resumen: Animación de todos los ejes](#resumen-animaci%C3%B3n-de-todos-los-ejes)  
  * [Vista explosionada](#vista-explosionada)  
* [Ensamblaje desde cero: Mesa de ikea](#ensamblaje-desde-cero-mesa-de-ikea)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

# Introducción

A partir de la versión **1.0**, **FreeCAD** incorpora un banco de trabajo para hacer **ensamblajes** y **vistas explosionadas**. En esta sesión aprenderemos su funcionamiento básico. Los ensamblajes nos permiten **construir virtualmente** nuestro diseño, y poderlo ver entero, en su conjunto  

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Intro-01.svg)  

# Ensamblaje de ejemplo: Pala de una excavadora

Antes de hacer nuestros propios ensambles, vamos a experimentar con uno de **ejemplo** que viene con FreeCad: **La pala de una excavadora**. Está accesible desde la pestaña de **Start** que aparece al arrancar FreeCad. 

## Cargando el ejemplo

Accedemos a la ventana de **Start**. Si la hemos cerrado o hemos desactivado la opción de que aparezca nada más arrancar, la podemos volver a activar Pinchando en el menú **Help/Start**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Intro-02.png)  

Aparece la pantalla inicial. Nos vamos a la parte inferior y pinchamos en el dibujo donde aparece la **excavadora**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Intro-03.png)   

Se nos **carga** el ejemplo de la pala de excavadora

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Excavadora-01.png)  

## Banco de trabajo Assembly

Vamos a interactuar con el ensamblaje. Lo primero es activar el **banco de trabajo Assembly**. Luego hacemos **doble click+** sobre el icono que pone **Assembly** en el **árbol de operaciones** de la izquierda

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Excavadora-02.png)  

¡Ya tenemos el banco activado! Ahora podemos **interactuar** con el ensamblaje

## Moviendo el Eje 1: Rotación de la pala

Vamos a ir moviendo poco a poco **todas las articulaciones**. Pinchando en las distintas piezas y **arrastrándolas** logramos el movimiento. ¡PERO CON CUIDADO!. Como es un diseño que no hemos creado nosotros, no conocemos las articulaciones. Así que iremos poco a poco

Empezamos primero moviendo la **pieza verde** de **la base**. Al pinchar sobre ella el cursor cambia forma de **mano con dedo**. Al **arrastrar** se mueve toda la pala de la excavadora, y vemos en la pantalla el **sistema de referencia** de **la articulación** que se mueve

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Excavadora-03-eje1.png)  

En esta **animación** vemos el proceso

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Excavadora-04-eje1.gif)  

Observa que ese eje **sólo** se puede mover arrastando la pieza verde de la base

## Moviendo el Eje 2: Hombro del brazo

Repetimos la operacion con siguiente articulación: La del hombro. Pinchamos en la pieza que está conectada a la base, y la **arrastramos** arriba y abajo para moverla

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Excavadora-06-eje2.png)  

En esta **animación** vemos el efecto. El brazo sube o baja:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Excavadora-07-eje2.gif)  

## Moviendo el Eje 3: Codo

El siguiente eje que movemos es el que está a continuación: el codo. Repetimos la operación. Pinchamos en la pieza y **la arrastramos**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Excavadora-08-eje3.png)  

En esta **animación** lo vemos en movimiento. El **codo** sube o baja:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Excavadora-09-eje3.gif)  

## Moviendo el Eje 4: Muñeca

Por último vemos la muñeca, que es el cuarto y último eje. Es el más difícil, porque su movimiento afecta a otras articulaciones. Pinchamos en **la pala** y **la arrastramos**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Excavadora-10-eje4.png)  

En esta **animación** vemos cómo se mueve:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Excavadora-11-eje4.gif)  

## Resumen: animación de todos los ejes

En esta **animación** movemos todos los ejes, uno por uno, a modo de **resumen**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Excavadora-12-todos.gif)  

## Vista explosionada

El ensamblaje también los sirve para crear **vistas explosionadas**, en las que se muestran todos los componentes separados, para ver todas las piezas y saber dónde encaja cada una

Vamos a generar una **vista explosionada** de la excavadora

Primero nos aseguramos que el ensamblaje está activo (Assembly en color blanco, resaltado y con el fondo azul). Luego pinchamos en el icono de crear una **vista explosionada**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Exploded-view-01.png)  

Nos aparece una **nueva carpeta** en el árbol, donde se guardarán las **vistas explosionadas** que generemos. Se abre el panel de **tareas**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Exploded-view-02.png)   

Para hacerlo rápido, vamos a genenerar un **explosionado radial**, que afecte a **todas las piezas**. Pinchamos en el icono **Explode radially**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Exploded-view-03.png)  

Se **seleccionan todas las piezas** y aparece el **sistema de ejes** que permite generar desplazamientos y rotaciones

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Exploded-view-04.png)  

Pinchamos en cualquiera de los ejes, por ejemplo el **eje x** (rojo) y lo **arrastramos**. Las piezas se empiezan a **separar**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Exploded-view-05.png)  

Soltamos el botón y vemos el **diagrama explosionado**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Exploded-view-06.png)  

En la carpeta **exploded view** aparece un nuevo objeto llamado también **exploded_view**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Exploded-view-07.png)  

Ahora pinchamos en el **botón OK** del panel de **tareas**. Las piezas vuelve a su lugar, y vemos el ensamblaje original. 

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Exploded-view-08.png)  

Si ahora hacemos doble click en el objeto **exploded view**, las piezas se separan y vemos de nuevo el diagrama explosionado

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Exploded-view-09.png)  

En esta **animación** vemos el proceso completo de **generación de la vista explosionada**, y cómo **cerrarla** y **activarla** de nuevo:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Exploded-view-10.gif)   

# Ensamblaje desde cero: Mesa de Ikea

Vamos a crear nuestro primer ensamblaje **desde cero**. El objeto elegido es esta [mesa de Ikea](https://www.ikea.com/es/es/p/lack-mesa-auxiliar-efecto-roble-tinte-blanco-70319028/) (Modelo Lack), formada por un **tablero rectangular** y **cuatro patas**. 

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Ejemplo-01-ikea-01-intro.png)  
(Fuente: [Web de Ikea](https://www.ikea.com/es/es/p/lack-mesa-auxiliar-efecto-roble-tinte-blanco-70319028/))  

Las patas están **fijadas** a la mesa mediante **articulaciones rígidas**, es decir, que **NO se pueden mover** (0 grados de libertad)

* **Plano del tablero de la mesa**:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L09/Ejemplo-01-ikea-02-planos-tablero.svg)  

* **Plano de las patas de la mesa**:

TODO
🚧 (DEBUG) 🚧

## Notas:
* Articulaciones de rotación: Piezas de mecano, con tornillos y tuercas
* Articulación de rotación: Motor/servo
* Articulaciones lineales
* Configuraciones de robots para practicar






## ¡A practicar!

## Reto 1: Mueble de ikea
* Elige un mueble de Ikea
* Modelado en 3D
* Haz el ensamblaje
* Genera los planos de las diferentes piezas que lo componen

* Reto 2: Robot manipulador
* Modela un robot manipulador de 4 grados de libertad
* Usa articulaciones de rotación
* Haz el ensamblaje
* Genera los planos de las diferentes piezas

# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Créditos

TODO

# Enlaces
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)



