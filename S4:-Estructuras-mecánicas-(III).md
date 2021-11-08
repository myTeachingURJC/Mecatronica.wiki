![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S04/Portada/Portada.png)  

# Sesión 4: Estructuras mecánicas (III)

* **Tiempo**: 2h 
* **Fecha**: Lunes, 08 de Noviembre de 2021
* **Objetivos de la sesión**:
  * Entender el funcionamiento de las 4 ruedas básicas
  * Estudiar el movimiento de los robots de tipo diferencial
  * Consteucción de robots diferenciales de 3 ruedas

## Contenido

* [Introducción](#introducci%C3%B3n) 
* [Tipos de ruedas](#tipos-de-ruedas)  
  * [Rueda estándar](#rueda-est%C3%A1ndar)  
  * [Rueda Loca](#rueda-loca)
  * [Ruedas Omnidireccionales](#ruedas-omnidireccionales)  
  * [Ruedas esféricas](#ruedas-esf%C3%A9ricas)  
* [Configuraciones de robots con ruedas](#configuraciones-de-robots-con-ruedas)  
  * [Configuraciones de 1 rueda](#configuraciones-de-1-rueda)  
  * [Configuraciones de 2 ruedas](#configuraciones-de-2-ruedas)  
  * [Configuraciones de 3 ruedeas](#configuraciones-de-3-ruedas)  
  * [Configuraciones de 4 ruedas](#configuraciones-de-4-ruedas)  
* [Robots de tipo diferencial](#robots-de-tipo-diferencial)  
  * [Construcción de robots diferenciales](#construcci%C3%B3n-de-robots-diferenciales)  
    * [Motores](#motores)  
    * [Chásis plano](#ch%C3%A1sis-plano)  
    * [Chásis en 3D](#ch%C3%A1sis-en-3d)  
    * [Servos como chásis](#servos-como-ch%C3%A1sis)  
    * [Ruedas motrices](#ruedas-motrices)  
  * [Ejemplos de robots diferenciales](#ejemplos-de-robots-diferenciales)  
* [Tiempo de Proyecto](#tiempo-de-proyecto)
* [¡A practicar!](#a-practicar)  
  * [Reto 1: Diseña tu pinza pasiva](#reto-1-dise%C3%B1a-tu-pinza-simple-pasiva)  
  * [Reto 2: Diseña la estructura de 3 paralelogramos pasiva del MeArm](#reto-2-dise%C3%B1a-la-estructura-de-3-paralelogramos-pasiva-del-mearm)
* [Autor](#autor)  
* [Licencia](#licencia)
* [Créditos](#cr%C3%A9ditos)
* [Enlaces](#enlaces)

## Introducción

Dentro de los **robots móviles terrestres** distinguimos entre los **robots bioinspirados**, que utilizan efectores que emulan a los de los animales (Ej. Patas) y **Robots móviles con Ruedas**

Las ruedas son un invento humano y NO se encuentran en la naturaleza. Ofrecen un **rendimiento altísimo** cuando el terreno es **plano** y **duro**. Por eso utilizamos **carreteras** asfaltadas para los coches y **railes** para los trenes

Las ruedas se usan en prácticamente todos los robots que tienen que realizar sus funciones en **interiores** (Casas, hospitales, museos...)

En esta sesión estudiaremos las **ruedas** y las **configuraciones** típicas que se suelen usar. Nos centraremos específicamente en los **robots diferenciles**, por su **fácil construcción** y **gran maniobrabilidad**

## Tipos de ruedas

Las **ruedas** se clasifican en **4 tipos** principales

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S04/ruedas-01.png)

### Rueda estándar

La rueda estándar tiene **dos grados** de libertad. Uno es el principal: La rotación alrededor de su eje de giro. El otro es **pivotaje** de la rueda sobre el **punto de contacto** con el suelo. Es el grado de libertad que **permite orientar la rueda** hacia otra **direccion** para que los vehículos puedan girar. Piensa en la rueda estándar como la rueda delantera de las bicicletas o patines: puede rodar, y la puedes cambiar de orientación con el manillar 

Este es un dibujo **genérico** de una rueda estándar

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S04/rueda-estandar-01.png)

La ruda está formada por **3 partes**:
* **Chásis de la rued**: es toda la parte circular
* **El eje de la rueda**: Eje que atraviesa el chásis, aldedor del cual la rueda rota
* **Soporte del eje**: Pieza donde está situado el eje principal, y que lo mantiene en su sitio 

Ambos grados de libertar pueden estar **actuados** o no, así como restringidos o no.

### Rueda Loca

Las ruedas locas tiene **2 grados de libertad**. Son muy parecidas a las ruedas estándares, pero el **eje del segundo grado de libertad** no pasa por el centro de la rueda, sino que está desplazado una distancia

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S04/rueda-loca-01.png)

Esta rueda típicamente se usa sin actuar sus grados de libertad, para tener un tercer punto de apoyo en los robots. Son las ruedas típicas que encontramos en las sillas de oficina con ruedas, los carritos de la compra, etc...

### Ruedas omnidireccionales

Son como las ruedas estándares, pero tienen unos **rodillos locos** que hacen que la **fricción** en el sentido lateral sea muy bajo, por lo que se pueden **desplazar lateralmente** además de hacia adelante y atrás

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S04/rueda-omni-01.png)

### Ruedas esféricas

Se pueden mover también en ambas direcciones: adelante-atrás y adelante-atrás. No necesitan un eje para establecer la dirección de movimeinto (igual que las omnidireccionales). Pueden ser activas o pasivas, pero típicamente se usan **pasivas** para tener un tercer punto de apoyo

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S04/rueda-esferica-01.png)

## Configuraciones de robots con ruedas

Para diseñar un robot móvil una primera decisión a tomer es el **número de ruedas** a usar y de **qué tipo**. Esto lo obtenemos según el tipo de **estabilidad** requerida, la **maniobrabilidad** y la **controlabilidad**

Según la **estabilidad** los robots los clasificamos en dos categorías:

* **Robots estáticamente estables**: Su **centro de gravedad** recae siempre dentro de la **proyección del polígono de apoyo** en el suelo, por lo que aunque no tengan alimentación no se caen. Estos robots son más sencillos de controlar

* **Robots dinámicamente estables**: El **centro de gravedad** no está dentro de la proyección del polígono de apoyo, y por tanto hay que forzarlo aplicando **fuerzas externas**. Hay que utilizar un sistema de control para "guardar el equilibrio"

### Configuraciones de 1 rueda

Los robots con 1 rueda **NO son estáticamente estables**: si quitamos la alimentación, se caerán, ya que sólo tienen un punto de apoyo. Para lograr que no se caigan tienen que tener un sistema de contrl para guardar el equilibrio. Son **dinámicamente estables**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S04/config-1-rueda-01.png)

Una configución posible sería utilizar una **rueda estándar motriz**, a la que se le añade un motor para convertirla también en rueda de dirección. Un motor hace que avance adelante/atrás, y el otro cambia la dirección de la rueda. Esto debe funcionar superpuesto al sistema de equilibrio

Otra posibilidad sería usando una **rueda esférica activa**, en la que podemos establecer el movimiento adelante/atras, izquierda/derecha, así como cualquier de sus combinaciones para que se mueve en cualquier dirección. Esta configuración también es **dinámicamente estable**

### Configuraciones de 2 ruedas

Las configuraciones de 2 ruedas **NO** son dinámicamente estables. Una muy típica es la usada en los Patines o bicis. La rueda trasera es la que realiza la **tracción** mientras que la rueda delantera es la de **dirección** 

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S04/config-2-ruedas-01.png)

Otra configuración es utilizar dos ruedas motrices en paralelo. Variando las velocidades de estas ruedas logramos que el robot cambie su dirección. Este tipo de tracción se denomina **tracción diferencial**, y se utiliza muchísimo en robótica

### Configuraciones de 3 ruedas

Todas las configuraciones de 3 ruedas son **Estáticamente estables**. La configuración más importante es la primera: formada por dos ruedas estándares de tracción (Tracción diferencial) y un tercer punto de apoyo para tener la estabilidad: una rueda loca o esférica pasivas

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S04/config-3-ruedas-01.png)

La segunda configuración está formada por dos ruedas motrices que giran a la misma velocidad porque están unidas por un eje. La rueda delantera es la que se usa de dirección (aunque NO es motriz)

La tercera configuracińo es muy parecida, pero ahora tanto la tracción como la dirección se encuentra en la rueda delantera. Las dos ruedas traseras son pasivas

La cuerta configuración está formada por 3 ruedas omnidireccionales colocadas formando **ángulos de 120** grados entre ellas. Esta configuración permite que el robot se puede mover en **cualquier dirección**, y con **cualquier orientación**

### Configuraciones de 4 ruedas

La primera configuración es la utilizada en los coches: dos ruedas motrices unidas por un eje y dos ruedas de dirección, también unidas por un eje. El eje de unión tiene que tener un **diferencial** para evitar que las ruedas derrapen (ya que en las curvas la rueda exterior tiene que poder girar más rápidamente que la interior)

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S04/config-4-ruedas-01.png)

La configuración dos se corresponde con un robot de **tracción diferencial** pero más estable que el de 3 ruedas: Dispone de **2 ruedas esféricas** o **locas pasivas** para tener 4 puntos de contacto con el suelo

LA tercera configuración está formada por **4 ruedas omnidireccionales** actuadas, que permiten al robot moverse en cualquier dirección y con cualquier orientación

## Robots de tipo diferencial

Los robots que tienen una configuración de **tracción diferencial** se llaman **robots de tipo diferencial**. La configuración diferencial mínima (estáticamente estable) es la que tiene **dos ruedas motrices** y una **rueda local** (o esférica) pasiva. En la mayoría de robots educativos las **ruedas motrices** están en **la parte delante** y la **rueda loca** en la **trasera**

Estos robots tiene una **maniobrabilidad** muy buena y el control es **muy sencillo**. El robot se mueve en línea recta (adelante o hacia atrás) si las velocidades angulares de las ruedas motrices son iguales. Si una rueda tiene una velocidad menor que la otra, el robot realiza **un arco** hacia la rueda de menor velocidad

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S04/diferencial-01.png)

En el caso extremo, cuando las **velocidades anguales son iguales** pero de **signo contrario**, el robot rota sobre sí mismo, cambiando su orientación (pero sin desplazarse)

Es la **diferencia de las velocidades** de las ruedas lo que **determina la trayectoria** que sigue el robot en un instante. Por eso se denominan **robots diferenciales**

### Construcción de robots diferenciales

La mayoría de **robots educativos** son de tipo diferencial porque son muy fáciles de construir y de controlar. Los elementos necesarios para su diseño y construcción son:

* **Dos ruedas estándares motrices**, que van acopladas directamente a los motores
* **Una rueda loca** o **esférica** pasiva, que sirve de punto de apoyo para mantener la estabilidad
* **Un chásis**, donde se sitúan los dos motores,  la rueda loca, la electrónica y las baterías

#### Motores

* **Servos de Rotación continua**. Muy compactos, fáciles de montar en el chásis y de acoplar a las ruedas. Control por velocidad (PWM específico del servo)

* **Motores paso a paso**. Control por posición. Permiten un control muy fino de la posición y orientación del robot, usando controladores sencillos en bucle abierto

* **Motores de CC con Reductora**. Control por velocidad (PWM)

#### Chásis plano

Un diseño muy sencillo es el de los robots diferenciales con **chásis plano**. Permite su construcción cortando el chasis directamente sobre el material: Madera, metacrilato o incluso cartón. El corte se puede hacer manualmente o con **cortadora láser**. También se fabrican muy bien con **impresoras 3D**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S04/diferencial-02.png)

El chásis tiene **vaciados** y **taladros**, para acoplar los motores y la rueda loca.  En este ejemplo se han usado motores CC, que normalmente son cilíndricos. Se han hecho **dos alojamientos rectangulares** para colocar los motores, que luego se fijan mediante **bridas**. Las ruedas se acoplan a los ejes de los motores por presión (aunque podría ser también con prisioneros)

En la parte trasera está atornillada la **rueda esférica**

#### Chásis en 3D

Para acoplar de manera **más robusta** los motores o servos se utilizan **alojamientos específicos** en 3D, con la huella del componente

Ej. Robot Beetle, Renacuajo, Miniskybot

#### Servos como chásis

Los **servos de rotación continua** nos permiten hacer **robots pequeños** y **muy compactos** por dos motivos:

* Los servos son compactos y se acoplan muy bien al resto de elementos  
* Los propios servos se pueden unir **formando ellos mismos el chásis**

Esta es la estructura utilizada en los Robots Miniskybot 0.1 y Icebot 1.0

#### Ruedas motrices

Una manera muy buena de construir las ruedas es mediante **Impresión 3D**. El diseño básico es un cilindro aplanado, en el que se hace un hueco para el alojamiento de la corona del servo, que se atornilla directamente. La rueda se encaja directamente en el eje del servo

La parte del neumático se implementa con una **junta tórica** de goma. Se imprime la rueda y luego se coloca la junta, quedando una rueda muy compácta, barata y fácil de usar

Esta es la rueda utilizada en el robot [Renacuajo](https://github.com/bq/printbots/tree/master/Renacuajo)

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S04/diferencial-03.png)

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S04/diferencial-04.jpg)  

Puedes encontrar más diseños en la página índice de la [Biblioteca de piezas para Printbots](http://www.iearobotics.com/wiki/index.php?title=Biblioteca_printbots)  

### Ejemplos de Robots diferenciales

* [Microbot Tritt](http://www.iearobotics.com/proyectos/tritt/tritt.html) (Año 1996). Uno de los primeros robots móviles educativos en España. Servos trucados

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/Tutorial-15/tritt.jpg)

* [Skybot](http://www.iearobotics.com/wiki/index.php?title=Skybot) (2004). Piezas cortadas por láser. **Servos Trucados**

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/Tutorial-15/Skybot-v1.0-foto1.jpg)

* [Miniskybot](http://www.iearobotics.com/wiki/index.php?title=Mini-Skybot)) (2010). El primer **printbot** móvil (Robot imprimible) del mundo. Fabricado con impresora 3D libre y que permitió su Telecopia. Servos Trucados

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/Tutorial-15/Miniskybot-v1.0-red-r1.jpg)

* [Icebot](https://github.com/Obijuan/icebot/wiki). Printbot mínimo. Objetivo de diseño inicial: no usar tornillos para que sea fácil de montar para niños. Estructura super simplificada para entender los principios básicos de los robots diferenciales. Es el robot utilizado en 
[Los tutoriales de FPGAs libres para Makers](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/VIDEO-15:-Servos-de-rotaci%C3%B3n-continua)  

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/Tutorial-15/icebot-0_1-01.jpg)

* [Renacuajo](https://github.com/bq/printbots/tree/master/Renacuajo)  
![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/Tutorial-15/renacuajo-0.png)

* [Beetle](https://github.com/bq/printbots/tree/master/Beetle)  
![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/Tutorial-15/beetle-image-1-v1_2.png)

* [Evolution](https://github.com/bq/printbots/tree/master/Evolution)  

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/Tutorial-15/Evolution.jpg)   

* [Escornabot](https://escornabot.com/es/index). Motores Paso a paso

![](https://escornabot.com/img/home/escornabot.png)  

* [Mclon](https://tecnoloxia.org/mclon/)  

![](https://raw.githubusercontent.com/maynej/mClon-Stemfie/main/Imatges/mClon-Stemfie.png)


## ¡A Practicar!

### Reto 1: Diseña tu propia rueda para conectar a un servo

* Diseña tu propia rueda para utilizarla con un servo de rotacion continua o algún motor en concreto
* Guías de diseño:
  * La rueda es un **Cuerpo**. Diséñala usando el banco de trabajo **Part design**
  * Para generar el hueco para la junta tórica diseña un sketch con la sección de revolución de la rueda
  * Al elemento base generado mediante revolución añade los vaciados, taladros y huecos necesarios

### Reto 2: Diseña tu chásis básico para un robot diferencial

* Diseña tu propio chásis básico, para practicar
* Guías de diseño:
  * Empieza haciendo un **chásis plano**. Sobre ella sitúa los alojamientos para los motores y la rueda loca
  * Si usas servos, crea algunas piezas de acople en L que vayan amarradas al propio chais y al servo

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Créditos

* [Rueda omnidireccional](https://github.com/gsegura96/FreeCAD-Omniwheel) en Freecad. Por Gustavo Segura

# Enlaces

* [Biblioteca PrintBots](http://www.iearobotics.com/wiki/index.php?title=Biblioteca_printbots)  
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
