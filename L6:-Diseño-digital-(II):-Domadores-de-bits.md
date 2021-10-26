![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L06/Portada/Portada.png)

# Sesión Laboratorio 6

* **Tiempo**: 2h
* **Fecha**: Martes, 26 de Oct de 2021
* **Objetivos de la sesión**: 
  * TODO

## Contenido 

* [Introducción](#introducci%C3%B3n) 
  * [FPGAs](#fpgas)  
  * [FPGAs Libres](#fpgas-libres)  
* [Colecciones de componentes](#colecciones-de-componentes)  
* [Cables y LEDs](#cables-y-leds)  
* [Resumen de tareas a realizar](#resumen-de-tareas-a-realizar)  
* [Conclusiones](#conclusiones)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

Recordamos nuestro modelo de robot. Hay un elemento, **el procesador** que es el realiza todo el procesamiento de la información: a patir de la información de **entrada** recibida por los **sensores** se genera una nueva información de **salida** para los **actuadores**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L06/intro-01.png)

Este procesamiento se puede realizar de diferentes formas. Típicamente se hace mediante **software**, usando un **computador**. En la **memoria** está almacenado el **software**, y la **CPU** va ejecutando las instrucciones

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L06/intro-02.png)

Es decir, que estamos a **Nivel de Software**. Sin embargo, también se puede realizar este procesamiento desde **niveles más bajos**: utilizando **circuitos digitales**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L06/intro-03.png)

Eso será lo que haremos: bajaremos hasta el **nivel de los bits** para tener intuición de lo que está ocurriendo ahí. A partir de ahora, resetea tu mente. Ólvídate del pensamiento software. ¡Vamos a pensar en Hardware!

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L06/intro-04.png)

### FPGAs

¿Cómo vamos a hacer nuestros circuitos digitales? Utilizando **FPGAs**

Cualquier **circuito digital**, por muy complicado que sea, está formado a nivel de electrónica digital sólo por **3 elementos**:

* **Cables**  : Transportar los bits de un sitio a otro
* **Puertas lógicas**: Combinar y transformar bits
* **Biestables**: Almacenar bits

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L06/FPGA-01.png)

Las **FPGAs** son un chips que contienen todos estos elmentos, pero están **SIN CONECTAR**. Y estas conexiones son **configurables**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L06/FPGA-02.png)

Hay unos bits, que se llaman **bits de configuración** que establecen estas uniones. Un bit a 1 hace que dos cables se conecten. Un bit a 0 hace que estén desconectados. Estableciendo las configuraciones correctas **generamos** nuestros circuitos  

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L06/FPGA-03.png)

El **flujo de trabajo** es el siguiente. Partimos de un **diseño fuente** de nuestro circuito, que puede ser bien un **esquema gráfico** o bien estar descrito utilizando un **lenguaje de descripción hardware** (Como VHDL o Verilog)

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L06/FPGA-04.png)

Una herramienta, conocida con el nombre de **sintetizador**, procesa el circuito y genera los **bits de configuración** necesarios para establecer las **conexiones** en la FPGA y obtener nuestro circuito original. Estos bits reciben el nombre de **Bitstream**. Son los que se envían a la FPGA para establecer su configuración

### FPGAs libres

Las FPGAs aparecieron en los años 80, sin embargo, la información sobre el **formato del bitstream** y la organización interna de los elementos en su interior **NO estaban disponibles**. Los fabricantes **no dan acceso** a esta información. Para usar las FPGAs **sólo lo puedes hacer con sus Herramientas**. No puedes crearte las tuyas propias por no tener acceso a esta información

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L06/FPGA-05.png)

Esto es algo particular del universo de las FPGAs, porque en otros ámbitos, como por ejemplo los procesadores, sí que estaba disponible la información sobre el formato de las instrucciones y su codificación en código máquina. Esto propición, desde sus orígenes, que apareciesen muchos compiladores y herramientas independientes, generándose un ecosistema muy rico, y dando lugar más adelante al ecosistema del software libre

Afortunadamente, en el 2015, la situación cambió, y gracias a la **Ingeniera Austriaca Claire Wolf** apareció el **primer sintetizador libre** de la historia. Esto fue un hito importantísimo, similar a la aparición del **GCC**, el primer compilador libre

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L06/FPGA-06.png)

A partir de ahí, la comunidad empezó a **documentar** las FPGAs. El nuevo ecosistema creado, para diferenciarlo del anterior, lo llamamos ecosistema de **FPGAs libres**. Y las FPGAs que están totalmente documentadas, las denominamos como **FPGAs Libres**

Actualmente, el proyecto de documentación y mantenimiento de las herramienta para FPGAs libres es [Symbiflow](https://symbiflow.github.io/)

### Icestudio

TODO

## Colecciones de componentes

* [iceK](https://github.com/FPGAwars/iceK): Constantes
* [iceWires](https://github.com/FPGAwars/iceWires): Cables y buses  
* [iceInputs](https://github.com/FPGAwars/iceInputs): Pulsadores y bits de entrada
* [iceSignals](https://github.com/FPGAwars/iceSignals): Gestión de sales de 1 bit
* [iceCounter](https://github.com/FPGAwars/iceCounter): Contadores
* [iceMux](https://github.com/FPGAwars/iceMux): Multiplexores y demultiplexores  
* [iceHearts](https://github.com/FPGAwars/iceHeart): Bombeo de bits (divisores)
* [iceFF](https://github.com/FPGAwars/iceFF): Biestables (Flip-flops)
* [iceArith](https://github.com/FPGAwars/iceArith): Operaciones aritméticas
* [iceComp](https://github.com/FPGAwars/iceComp): Comparadores
* [iceRok](https://github.com/FPGAwars/iceRok): Mediciones y visualización el PulseView
* [iceMachines](https://github.com/FPGAwars/iceMachines): Máquinas
* [iceRegs](https://github.com/FPGAwars/iceRegs): Registros
* [iceSerial](https://github.com/FPGAwars/iceSerial): Comunicaciones serie
* [iceGates](https://github.com/FPGAwars/iceGates): Puertas lógicas
* [iceMem](https://github.com/FPGAwars/iceMem): Memorias
* [iceMeassure](https://github.com/FPGAwars/iceMeasure): Mediciones  

## Cables y LEDs

### Reto 1: Encender un LED

* Bit constante
* Pin de salida
* Síntesis del circuito 
* Cambiar pin de salida para ir hacia otro LED
* Cambiar pin de salida para ir hacia otra salida de la placa (D0, GP1...)

#### Explorando el ejemplo

* Añadir comentarios: Markdown
* Entrar en el bloque Bit 1
* código Verilog
* Pin de salida del bloque (verde)
* Edición del bloque

#### Navegación en Icestudio
* Zoom in/ Zoom-out
* Desplazamiento
* Selección de bloques
* Centrado del circuito: ctr-1
* Pantallazo: ctrl-P

### Reto 2: Encender dos LEDs
* Copy & paste del reto 1
* NO PUEDE HABER DOS SALIDAS IGUALES!!
* Tampoco puede tirar dos cables a la misma salida
* IDEA: Dos circuitos en paralelo
* Colocar un bit 0 sobre un bit a 1
* Mostrar que se colocan unos bloques sobre otros para sustituir
* Borrar bloque 0
* Tirar un segundo cable
* Mover el cable

#### Practicando con el cableado

* **Ejercicio 2-1**: Encender 4 LEDs
* **Ejercicio 2-2**: Encennder 8 LEDs

### Reto 3: Encendiendo un LED con etiquetas

* Problema del cableado
* ¡Usamos etiquetas!
* Etiqueta entrada - etiqueta de salida
* Conexión etiqueta de salida a dos LEDs
* Dos etiquetas de salida iguales
* ¡Cuidado con el nombre etiquetas! si no coinciden: no es un error. Simplemente no hay conexión, igual que si los bloques están separados (En el TODO para versiones futuras)
* Cambio de color en etiquetas


## Entradas y pulsadores

### Reto 4: Pulsador controlando un LED

* Pin de entrada
* Pulsadores de entrada: SW1 y SW2
* Control directo del botón al LED
* No pulsado: entra un 0
* Pulsado: entra un 1
* Circuito **sin memoria**: el estado del LED depende del presente
* ¿Cómo se programaría esto en arduino?. Pensamiento secuencial


## Resumen de tareas a realizar

TODO

## Conclusiones

TODO

# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Créditos

TODO
* Carlos Venegas (Charli)
* Jesus Arroyo
* Claire Wolf

# Enlaces
 
* [Placa Alhambra II: En github](https://github.com/FPGAwars/Alhambra-II-FPGA)  
* [Videoblog. Capítulo 27: FPGA: La placa Alhambra-II](https://github.com/Obijuan/videoblog/wiki/Cap%C3%ADtulo-27:-FPGA:-La-placa-Alhambra-II)  
* [I taller de FPGAs Libres. ETSIT-URJC](https://github.com/myTeachingURJC/2019-I-Taller-FPGAs-Libres-ETSIT-URJC/wiki)  
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)



