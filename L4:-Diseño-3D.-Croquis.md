![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/Portada/Portada.png)  

# Sesión Laboratorio 4

* **Tiempo**: 2h
* **Fecha**: Martes, 11 de Oct de 2021
* **Objetivos de la sesión**: 
  * Entender las operaciones de extrusión
  * Diseñar piezas sencillas mediante croquis 2D en Freecad
  * Aprender la técnica de diseño de Restricciones de boceto
  * ¡Practicar!

## Contenido 

* [Introducción](#introducci%C3%B3n) 
* [Operaciones fundamentales con croquis](#operaciones-fundamentales-con-croquis)  
  * [Extrusión](#extrusi%C3%B3n)  
  * [Revolución](#revoluci%C3%B3n)  
  * [Vaciado](#vaciado)  
* [Creando croquis](#creando-croquis)  
  * [Importando ficheros SVG](#importando-ficheros-svg)  
  * [Part: Formas 2D predefinidas](#part-formas-2d-predefinidas)  
  * [Draft: Dibujando figuras](#draft-dibujando-figuras)  
  * [Sketcher: Restricciones de boceto](#sketcher-restricciones-de-boceto)  
* [Diseñando con restricciones de boceto](#dise%C3%B1ando-con-restricciones-de-boceto)  
  * [Ejemplo 1: Ficha de casino](#ejemplo-1-ficha-de-casino)  
  * [Ejemplo 2: Base rectangular](#ejemplo-2-base-rectangular)  
    * [Construcción a partir de líneas](#construcci%C3%B3n-a-partir-de-l%C3%ADneas)  
    * [Construcción mediante multilíneas](#construcci%C3%B3n-mediante-multil%C3%ADneas)  
    * [Construcción mediante multilíneas y restricciones automáticas](#construcci%C3%B3n-mediante-multil%C3%ADneas-y-restricciones-autom%C3%A1ticas)  
    * [Construcción mediante rectángulo](#construcci%C3%B3n-mediante-rect%C3%A1ngulo)  
    * [Pertenencia de un punto a un segmento](#pertenencia-de-un-punto-a-un-segmento)  
  * [Ejemplo 3: Base rectangular con taladro](#ejemplo-3-base-rectangular-con-taladro)  
  * [Ejemplo 4: Prisma de base triangular](#ejemplo-4-prisma-de-base-triangular)  
* [Part design: Operaciones encadenadas](#part-design-operaciones-encadenadas)  
* [¡A practicar!](#a-practicar) 
  * [Reto 1: Moneda corazón](#reto-1-moneda-coraz%C3%B3n-svg)  
  * [Reto 2: Cabeza de robot](#reto-2-cabeza-de-robot)  
  * [Reto 3: Pieza de mecano](#reto-3-pieza-de-mecano)  
  * [Reto 4: Soporte para móvil](#reto-4-soporte-para-m%C3%B3vil)  
  * [Reto 5: Ficha](#reto-5-ficha)  
  * [Reto 6: Tope con tornillo y tuerca](#reto-6-tope-con-tornillo-y-tuerca)
* [Resumen de tareas a realizar](#resumen-de-tareas-a-realizar)  
* [Conclusiones](#conclusiones)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

Además de la **geometría constructiva**, que vimos en la sesión anterior, los **diseños 3D** se pueden realizar a partir de **dibujos 2D**, que llamamos **croquis** o **planos**. Estos esquemas definen la **forma** que tiene una parte de nuestra pieza, así como sus **dimensiones**

## Operaciones fundamentales con croquis

Una vez que disponemos de un **croquis en 2D**, apoyado sobre un plano, podemos aplicarle varias **operaciones** para convertirlo en un **objeto sólido tridimensional**

### Extrusión

La operación fundamental es la **extrusión**, que consiste en **estirar** el objeto en una tercera dimensión, para darle volumen. La extrusión típica es la **extrusión normal** o **extrusión recta**, en la que el croquis se estira a lo largo de un eje perpendicular al plano en el que está situado

* **Estrusión normal**: Tenemos nuestro croquis (un cuadrado) situado sobre el plano xy. Si le aplicamos una extrusión normal obtenemos un prisma recto, cuya base es el propio croquis

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/extrusion-01.png)

* **Extrusión oblicua**: Se utiliza otra dirección de extrusión diferente a la normal

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/extrusion-02.png)

* **Extrusión por trayectoria**: Una sección se extruye a lo largo de una trayectoria definida en otro croquis

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/extrusion-03.png)

### Revolución

Se define un croquis al que se le aplica **una rotación** alrededor de un **eje de revolución**, generando el objeto sólido. Este es un ejemplo de la creación de un cono truncado

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/extrusion-04.png)

### Vaciado

El vaciado es la **eliminación de material** de un **sólido** previamente creado. La manera de hacerlo es **generar el sólido que se quiere eliminar** del original a partir de **croquis**, realizar una **operación de extrusión** y luego realizar la **operación booleana de sustracción**

Sin embargo todo eso se puede realizar **directamente**, aplicando una **operación de vaciado** definida  en el propio croquis. En este ejemplo se muestra el **vaciado de un cilindro**. Se le sustrae el material definido por un croquis rectangular, mediante **extrusión normal**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/extrusion-05.png)

## Creando croquis

Los croquis se pueden hacer de múltiples maneras

### Importando ficheros SVG

Una forma es realizar los **dibujos 2D** en otro programa, como por ejemplo **inkscape** y luego **importarlo a FreeCAD**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/croquis-01.png)

Una vez importado aplicamos las **operaciones de extrusión**, como por ejemplo una **extrusión normal**, para obtener un **corazón en 3D**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/croquis-02.png)

### Part: Formas 2D predefinidas

Desde el **banco de trabajo PART** de Freecad, se disponen de **formas 2D paramétricas** ya creadas, que podemos usar para aplicar extrusiones. Se encuentra en la opción **Create primitives...**. En este ejemplo se ha colocado un **hexágono**, al que luego se le ha aplicado una **extrusión normal**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/croquis-03.png)

Otras formas disponibles son: circunferencias, elipses, espirales...

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/croquis-04.png)

### Draft: Dibujando figuras

El [banco de trabajo Draft](https://wiki.freecadweb.org/Draft_Workbench) permite hacer **dibujos 2D**, así como importar planos hechos en otros formados: dxf, dwg... Aunue los objetos son planos, este módulo permite trabajar dentro de un entorno 3D. Dispone de la opción para *ajustar*, por lo que se pueden seleccionar los puntos finales, puntos medios, etc...

Todas estas figuras se pueden **extruir** para generar objetos 3D

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/croquis-05.png)

### Sketcher: Restricciones de boceto

El [banco de trabajo Sketcher](https://wiki.freecadweb.org/Sketcher_Workbench) sirve para crear croquis, utilizando la técnica de **Restricciones de bocetos**. La veremos más en detalle en la siguiente sección. Se basa en **describir** nuestro croquis desde lo **general a lo particular**, introduciendo **restricciones** que **reducen los grados de libertad del diseño** hasta tenerlo **totalmente definido**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/croquis-06.png)

## Diseñando con Restricciones de boceto

Vamos a aprender a diseñar **croquis simples** usando la técnica de **Restricciones de bocetos**. Abrimos el banco de trabajo **Sketcher**

### Ejemplo 1: Ficha de casino

La [Ficha de casino](http://www.iearobotics.com/wiki/index.php?title=Objeto_3D:Ficha_de_casino) es el objeto "Hola Mundo" de la impresión 3D, utilizado para comprobar el funcionamiento de una impresora 3D una vez montada

* **Dimensiones**:
  * **Diámetro**: 40mm
  * **Altura**: 3mm

Vamos a diseñarla creando un boceto al que le aplicamos una **restricción de diámetro** y otra de **coincidencia** de su centro. Así pasamos de un objeto que tiene **3 GDL** a otro con 0 GDL

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-01.png)

Una vez terminado el boceto, lo extruimos desde el **banco de pruebas Parts**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-02.png)

* Las restricciones que incluyen medidas (radios, diámetros, cotas, distancias...) son accesibles como **propiedades**, fuera del banco de pruebas sketcher. Al cambiarlas, el objeto creado mediante extusión se **recalcula**

### Ejemplo 2: Base rectangular

Haremos otro objeto muy sencillo: un **rectángulo**, pero lo haremos de diferentes maneras para aprender a manejar y entender las **restricciones**. Este es el objeto final a obtener:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-03.png)

#### Construcción a partir de líneas

* Desactivar el grid: **show grids**
* Desactivar la opción **autoconstraints**
* Colocar una línea: 4 DOF: 2 de cada extremo. Otra forma de verlo es que es un solido no rígido. Tiene 3 DOF más la longitud de la línea
* Colocar 3 líneas más: En total hay 16 DOF libres
* Nuestra misión es construir el rectángulo y reducir sus DOF a 0

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-04.png)

* Aplicamos **restricciones de coincidencia** para **unir** las líneas. Cada restricción elimina 2 DOF. Por tanto ahora pasamos a 8 DOF 

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-05.png)

* Las restricciones se pueden **borrar** en cualquier momento
* Aplicamos dos **restricciones de verticalidad** y 2 de **restricciones de horizontalidad**. Nos quedan 4 DOF. Estas restricciones también se pueden eliminar en cualquier momento

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-06.png)

* Aplicamos un **restricción de longitud horizontal** (40mm) y otra **restricción de longitud vertical** (20mm)
* Finalmente aplicamos otra **restricción de coincidencia** entre el **punto inferior izquierdo** del rectángulo y el **origen**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-07.png)

* El boceto ahora está **totalmente restringido**. Tiene **0 DOF**, y por eso se pone de **color verde**
* El croquis está listo para extruirse
* Cambiar los nombres de las restricciones a lx y ly
* Cambiar las propiedades desde part para ver cómo cambia el objeto

#### Construcción mediante multilíneas

* Borramos el boceto y empezamos desde cero
* Construimos un paralelogramo usando la herramienta de **multilínea**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-08.png)

* Esta herramienta **crea automáticamente** las **restricciones de coincidencia** entre los puntos de las líneas. El esquema tiene **8 DOF**  
* Ahora repetimos lo mismo que en el caso anterior: restricciones de **verticalidad**, **horizontalidad**, **longitud vertical**, **longitud vertical** y **coincidencia** con el origen
* Nuestro diseño está **totalmente restringido**

#### Construcción mediante multilíneas y restricciones automáticas

* Borramos el boceto y partimos de uno nuevo en blanco
* Activamos la opción de **Auto constraints**. Esta opción introduce **automáticamente** las **restricciones de verticalidad** y **horizontalidad** cuando dibujamos las líneas en esas orientaciones. Esto nos ahorra trabajo
* También se introduce automáticamente la **restricción de coincidencia** con el último punto

#### Construcción mediante rectángulo

* Los anteriores apartados los he usado para mostrar todas las ideas que hay detrás de un rectángulo. Para crear el rectángulo la opción más rápida es usar la **herramienta de creación de rectángulos** que directamente **nos añade las restricciones anteriores** de coincidencia, verticalidad y horizontalidad. El rectángulo creado tendrá **4 DOF**

#### Pertenencia de un punto a un segmento

* Una restricción que se usa mucho es la de pertenencia de un punto a un segmento. En este caso lo vamos a usar para ajustar los segmentos inferior e izquierdo a los ejes x e y respectivamente. Esto nos deja 2 DOF

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-09.png)

### Ejemplo 3: Base rectangular con taladro

Si hacemos un boceto con una **forma externa** que tiene otras **formas en su interior**, al realizar la extrusión la herramienta asume que las formas interiores con vaciados. Como ejemplo vamos a hacer una **base cuadrada con un taladro en el centro**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-14.png)

* Insertamos un rectángulo: 4 GDL
* Aplicamos una **restricción de simetría** en el origen: Se nos queda en 2 GDL

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-10.png) 

* Como es una **base cuadrada**, aplicamos una **restricción de igualdad**, para que un segmento vertical y otro horizontal tengan las mismas dimensiones (¡OJO! Si marcamos más de 2 segmentos estaremos SOBRE-restringiendo el diseño, y dará error)

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-11.png)

* Ahora ponemos una **circunferencia** en el origen y restringimos su diámetro a 10mm

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-12.png)

* Por último restringimos la dimensión de uno de los lados (vertical u horizontal)

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-13.png)

Al extruir veremos cómo nos crea el **vaciado interior**

### Ejemplo 4: Prisma de base triangular

Vamos a hacer este prisma de base triangular (triángulo isósceles), situado a lo largo del eje y

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-19.png)

* Creamos un boceto nuevo en el plano zx
* Usando la **multilínea** hacemos un triángulo cualquiera, apoyado sobre el eje horizontal y el vértice superior en el eje vertical. Todos los vertices quedarán **restringidos a los ejes**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-15.png)  

* Aplicamos una **restriccion de simetría** a los vértices izquierdo y derecho alrededor del **eje vertical**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-16.png)

* **Fijamos el ángulo** del segmento izquierdo con respecto a la base del triángulo: 45 grados

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-17.png)

* Por último **fijamos la longitud de la base**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/sketch-18.png)

* Ahora ya extruimos

## Part design: Operaciones encadenadas

* Diseños complejos
* Unidad de diseño: El **cuerpo**. Es un **contenedor** que contiene todas las operaciones a realizar  
* **Sólido contiguo único**: Objeto creado a partir de un trozo original de material. No tiene partes fijadas con pegamento, tornillos, soldaduras, etc... (Ej. simil de la arcilla)  
* Ejemplo: Tapón para eje (tope). Es una pieza compuesta de tres operaciones
  * Extrusión del cuerpo
  * Extrusión de la cabeza cilíndrica con vaciado interno

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/part-design-01.png)

* Vamos al Banco de trabajo **Part design** y creamos un objeto nuevo (body)
* Creamos un boceto en el plano xy, y lo extruimos 3mm

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/part-design-02.png)

* Ahora creamos otro boceto sobre el plano xy, con dos circunferencias para hacer la parte exterior e interior de la cabeza

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/part-design-03.png)

* Así queda la pieza terminada:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/part-design-04.png)

## ¡A Practicar!

Para practicar las diferentes técnicas de dibujo te propongo estos retos. Aprovecha además, para subirlos al repositorio **Mecatrónica-2021-2022**, e incluirlos en tu bitácora (en la wiki)

### Reto 1: Moneda Corazón SVG

Crea una **moneda** con un **vaciado en forma de corazón**, como el mostrado en este dibujo:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/Reto-1-1.png)

Haz los dibujos de la moneda y el corazón en un **fichero SVG** (con Inkscape) e impórtalos en **freecad**. Utilizando la **operación de diferencia** haz el vaciado en forma de corazón

### Reto 2: Cabeza de robot

Crea una cabeza de robot como la mostrada en este dibujo, utilizando el **sketcher** y extruyendo desde **Parts**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/Reto-2-1.png)

Haz un boceto como el mostrado en esta figura (fíjate que tiene 14 grados de libertad). No hace falta que los fijes. Activa la regilla (grid) y úsala para el dibujo. Pon el tamaño de los ojos que quieras

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/Reto-2-2.png)

### Reto 3: Pieza de mecano

Dibujar una pieza de mecano de 5 agujeros, con el agujero central situado en el origen:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/reto-3-2.png)

A partir de un croquis como este:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/reto-3-1.png)

Utiliza las **restricciones de igualdad** para que todos los taladros sean igual. Usa también las **restricciones de simetría** para que las posiciones de los botones de la derecha sean las mismas que los de la izquierda

Sitúa el boceto en el **plano xy**, y **extrúyelo** 3mm en **dirección normal** usando el **banco de trabajo Part**

### Reto 4: Soporte para móvil

Crea un soporte para el teléfono móvil como este:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/reto-4-1.png)

Coloca el boceto en el plano zy. Extrúyelo 28mm a lo largo del eje , usando el **banco de trabajo Parts**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/reto-4-2.png)

### Reto 5: Ficha

Construye esta ficha en 3D, para jugar a juegos de mesa:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/reto-5-1.png)

Hazlo a partir de este boceto sobre el **plano zx**, y **extrúyelo alrededor del eje z** usando el banco de pruebas Part

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/reto-5-2.png)

### Reto 6: Tope con tornillo y tuerca

Diseña este **tope de eje** con **tornillo** y **alojamiento para tuerca**, utilizando el banco de prueba **Part Design**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/reto-6-1.png)

Está formado por la siguiente **cadena de operaciones**, definidas por sus **croquis** correspondientes:

* **Extrusión del cuerpo**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/reto-6-2.png)

* **Vaciado del hueco del tornillo**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/reto-6-3.png)

* **Vaciado del hueco de la tuerca**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L04/reto-6-4.png)

## Resumen de tareas a realizar

- [ ] Haz los ejemplos mostrados en esta sesión, para practicar
- [ ] ¡Haz todos los retos que puedas!

## Conclusiones

TODO

# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Créditos


# Enlaces

* [Taller Freecad en la Universidad de Huelva](https://github.com/Obijuan/mycourses/wiki/2017-04-21-Taller-Freecad-ETSI-OSL-UHU)  
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)

