![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L03/Portada/Portada.png)  

# Sesión Laboratorio 3

* **Tiempo**: 2h
* **Fecha**: Martes, 5 de Oct de 2021
* **Objetivos de la sesión**: 
  * Introducción al diseño 3D
  * Introducción al programa FreeCAD
  * Primeros diseños con FreeCAD
  * ¡Practicar!

## Contenido 

* [Introducción](#introducci%C3%B3n)  
* [Introducción a FreeCAD](#introducci%C3%B3n-a-freecad)  
  * [Tutoriales de FreeCAD](#tutoriales-freecad)  
  * [Navegación básica](#navegaci%C3%B3n-b%C3%A1sica)  
    * [Ejemplo 1: Prusa i3](#ejemplo-1-prusa-i3)  
    * [Ejemplo 2: Cúpula geodésica (Domo)](#ejemplo-2-c%C3%BApula-geod%C3%A9sica-domo)  
* [¡A practicar!](#a-practicar) 
  * [Reto 1: Cabeza de un robot](#reto-1-cabeza-de-un-robot)  
  * [Reto 2: Dibuja un eslabón utilizando guías y ajustes a elementos](#reto-2-dibuja-un-eslab%C3%B3n-utilizando-gu%C3%ADas-y-ajustes-a-elementos)  
  * [Reto 3: Dibuja un eslabón con medidas](#reto-3-eslab%C3%B3n-con-medidas)  
  * [Reto 4: Cadena cinemática](#reto-4-cadena-cinem%C3%A1tica)  
  * [Reto 5: Calcando a Pepper](#reto-5-calcando-a-peper)  
* [Resumen de tareas a realizar](#resumen-de-tareas-a-realizar)  
* [Conclusiones](#conclusiones)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

TODO

## Introducción a FreeCAD

* [FreeCAD](https://www.freecadweb.org) es un programa de diseño 3D **Libre** y multiplataforma
* La versión que usaremos en este curso es la última estable: **0.19**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L03/Intro-1-Freecad-info.png)

* [FreeCAD en el github](https://github.com/FreeCAD)

Las fuentes de FreeCAD están en el repositorio en Github. Echemos un vistazo, a ver qué se cuece

### Tutoriales FreeCAD

Puedes aprender sobre FreeCAD con estos **Videotutoriales**. Son un poco antiguos, y se basan en la versión 0.13 de FreeCAD, que está obsoleta. Pero te pueden ayudar a comenzar y a familiarizarte con el diseño 3D

* **FreeCAD. Temporada I** ([Wiki](http://www.iearobotics.com/wiki/index.php?title=Dise%C3%B1o_de_piezas_con_Freecad)) ([Vídeos](https://www.youtube.com/watch?v=2_DbFzFV9D4&list=PLmnz0JqIMEzWQV-3ce9tVB_LFH9a91YHf))

* **FreeCAD. Temporada II** ([Wiki](http://www.iearobotics.com/wiki/index.php?title=Tutorial_Freecad._Temporada_2)) ([Vídeos](https://www.youtube.com/playlist?list=PLmnz0JqIMEzUqEM-nxqhZoDaqszVXijOb))

### Navegación básica

¡Empezamos con FreeCAD! Vamos a navegar por algunos **proyectos ya hechos**, para familiarizarnos con la interfaz gráfica y la navegación en 3D

#### Ejemplo 1: Prusa i3

Vamos a ver el **modelo 3D** de la impresora 3D **Prusa i3**. Descarga este fichero:  [01-prusa-hephestos-assembly.fcstd](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/01-intro/01-prusa-hephestos-assembly.fcstd). Lo abrimos con FreeCAD (File/Open)

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L03/Intro-2-Prusa-i3.png)

El fichero pesa bastante, por lo que FreeCAD **tardará unos minutos en abrirlo**. Este modelo contiene sólo el **ensamblaje de la Impresora**. Para ver cómo están modelados los diferentes elementos consultar:

* [Pieza de la impresora Prusa Hephestos en Github](https://github.com/bq/prusa-i3-hephestos)
* [Vitaminas y electrónica: En la biblioteca de piezas de FreeCAD](https://github.com/FreeCAD/FreeCAD-library)

#### Notas
* Enseñar a cambiar el estilo de la navegación
* Configurar para navegación Blender
* Zoom in/out: Con rueda del ratón
* Rotación de la cámara: Apretar botón central + mover ratón
* Desplazamiento de la cámara: Apretar botón central + mover ratón + shift
* Ajustar el modelo 3D a la pantalla
* Ajustar el modelo 3D seleccionado a la pantalla 
* Vista ortográfica / perspectiva (teclas p, o)
* Botón de vistas: axonometrica, frontal, lateral, superior
* Botón de estilo
* crear una vista nueva
* Organizar las ventanas en mosaico
* Acoplar/desacoplar ventanas (teclas d, u)
* Quitar y poner panel (vista combinada)
* Desacoplar panel
* Ocultar/ver piezas (espacio)
* Arbol de piezas
* Vistas: Congelacion y almacenamiento

#### Ejemplo 2: Cúpula geodésica (domo)

En este ejemplo vemos una **cúpula geodésica**, formada por varillas de madera y piezas impresas, de 4m de diámetro y 2m de alto

* Descarga y abre este fichero: [02-domo-3D.fcstd](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L03/01-Intro-Freecad/02-domo-3D.fcstd)

![](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/wiki/Freecad-Intro-04-domo.png)

* Abrir el fichero: [02-domo-3D.fcstd](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/01-intro/02-domo-3D.fcstd)

* [Aquí puedes encontrar más información sobre el domo y su montaje](https://github.com/TecnoLab/domocraft/wiki)

#### Notas
* Ver las diferentes carpetas del domo
* Ver las piezas impresas de cerca
* Ver la lista de materiales

#### Ejercicio: Configurar la pantalla de FreeCAD para mostrar 3 vistas: plata (superior), alzado (frontal) y axonométrica

![](https://github.com/Obijuan/mycourses/raw/master/2017-04-21-UHU-Huelva-FreeCAD/wiki/Freecad-Intro-05-domo-vistas.png)

## TODO

Taller Freecad en la Universidad de Huelva: https://github.com/Obijuan/mycourses/wiki/2017-04-21-Taller-Freecad-ETSI-OSL-UHU



## ¡A Practicar!

Para practicar las diferentes técnicas de dibujo te propongo estos retos. Aprovecha además, para subirlos al repositorio **Mecatrónica-2021-2022**, e incluirlos en tu bitácora (en la wiki)

### Reto 1: Cabeza de un robot

### Reto 2: Dibuja un eslabón utilizando guías y ajustes a elementos


### Reto 3: Eslabón con medidas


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

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)

