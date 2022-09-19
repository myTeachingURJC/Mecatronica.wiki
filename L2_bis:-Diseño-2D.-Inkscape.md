![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L2-bis/Portada/Portada.png)  

# Sesión Laboratorio 2

* **Tiempo**: 2h
* **Fecha**: Martes, 20 de Septiembre de 2021
* **Objetivos de la sesión**: 
  * Manejo de la wiki de github
  * Familiarzarse con el formato Markdown
  * Introducción al diseño 2D
  * Primeros diseños con Inkscape
  * Formato SVG
  * ¡Practicar!

## Contenido 

* [Introducción](#introducci%C3%B3n)  
* [Repositorios de trabajo](#repositorios-de-trabajo)  
  * [Repositorio Mecatronica-Proyecto](#repositorio-mecatronica-proyecto)  
  * [Repositorio Mecatronica-2022-2023](#repositorio-mecatronica-2022-2023) 
* [Parte I: Wiki y Markdown](#parte-i-wiki-y-markdown)  
* [Parte II: Diseño 2D e Inkscape](#parte-ii-dise%C3%B1o-2d-e-inkscape)  
  * [Mapa de bits](mapa-de-bits)
  * [Gráficos vectoriales](#graficos-vectoriales)  
  * [El formato SVG](#el-formato-svg-scalable-vector-graphics)  
  * [El programa Inkscape](#el-programa-inkscape)  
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

En esta sesión aprenderemos a manejar la **Wiki de Github** usando el lenguaje de markado **Markdown**. En la segunda parte veremos técnicas y conceptos de **diseño 2D**, que practicaremos con el programa de dibujo vectorial **Inkscape**

En esta wiki está el guión de lo que haremos, pero todavía no está la documentación completa. Todas las demostraciones se harán presencialmente

## Repositorios de trabajo

En la asignatura trabajaremos con **dos repositorios**: El **repositorio del proyecto** y un **repositorio personal**. Ambos serán **públicos**

### Repositorio: Mecatronica-Proyecto

El **proyecto de mecatrónica** lo realizarás con tu **grupo de trabajo** en un **repositorio público de Github**. Primero debéis elegir a un **representante** de vuestro grupo de trabajo

* El **representante** de cada grupo deberá **crear** el repositorio: **Mecatronica-Proyecto**. En ese repositorio se almacenarán todos los ficheros del proyecto (dibujos, imágenes, archivos 3D, código...)

* El **representante** del grupo deberá dar **permisos de escritura** en ese repositorio a **todos** los **miembros de su grupo de trabajo**, para que puedan hacer sus *commits* directamente (Los miembros también pueden hacer un *fork* y emitir *pull-request*, pero es más rápido y fácil si envían directamente los commits)

* La **memoria del proyecto** se realizará en formato **markdown** en la wiki del proyecto

* El **representante deberá crear** la wiki, y dar permisos al resto de miembros de su grupo para editarla

* En la **página principal de la wiki** deberá figurar también la información de todos los miembros del grupo, con los enlaces a sus cuentas de github

### Repositorio: Mecatronica-2022-2023

Cada uno de los miembros (incluido el representante) deberán **crear un repositorio** personal llamado **Mecatronica-2022-2023**. Este repositorio también será **público**, y en él se irán subiendo todos los archivos relativos a las pruebas/experimentos que cada uno realiza para aprender o practicar

En este repositorio se debe crear otra **wiki** que alojará la **bitácora de trabajo personal** de cada uno: dibujos, diseños, ... en general la **evolución personal** dentro del proyecto. Las bitácoras son **documentos personales** y por tanto el lenguaje puede ser coloquial y poco preciso. Dan una idea cómo has ido **evolucionando** en el proyecto: qué cosas estás aprendiendo, qué diseños estás haciendo, qué errores se han producido y cómo se han solucionado. Todo esto a título personal. Muchos de estos elementos luego se utilizarán en la memoria final del proyecto (en el repositorio Mecatronica-Proyecto)

El objeto de esta bitácora, además de servir de documentación, es la de **practicar el uso de las wiki** y el **Markdown**. ¡La única manera de aprender es practicando!

## Parte I: Wiki y Markdown

* [Markdown](https://es.wikipedia.org/wiki/Markdown). Lenguaje de marcado ligero
* Tutorial en vivo sobre el uso de la wiki (Pendiente de documentarse)
  * Crear el repositorio **Mecatronica-2022-2023**
  * Crear la wiki
  * Editar la wiki
  * Elementos de Markdown
  * Subiendo imágenes
  * La wiki es otro repo
  * Creando una barra lateral personalizada
  * Extensión: Markdown PDF
  * El fichero README.md y otros .md
  * Practicar: Página principal que contenga información sobre tí (¡¡no pongas información personal!!)

## Parte II: Diseño 2D e Inkscape

En esta parte empezaremos a practicar con el **diseño 2D**, aprendiendo **técnicas básicas**. Usaremos el programa **Inkscape**

Los **gráficos generador por ordenador** son de dos tipos: **Mapas de bits** y **gráficos vectoriales**

### Mapa de bits

Las imágenes están formadas por una **rejilla de píxeles**. Reciben también el nombre de imágnes ráster (o imágenes de pixels). Cada posición de la rejilla contiene el **color del píxel**

Si se hace **zoom** de estas imágenes se podrán ver los píxeles

### Graficos vectoriales

Los gráficos están definidos por ecuaciones matemáticas que modelan los diferentes elementos: rectas, curvas, polígonos... A partir de estos modelos se obtienen los píxeles a mostrar. Permite **zoom infinito**. No se aprecian los píxeles

### El formato SVG: Scalable Vector Graphics

Formato de gráficos vectoriales 2D, que está estandarizado por el W3C. Se ha integrado como parte de las tecnologías web. Los ficheros en formato SVG con ficheros de texto, definidos en **XML**

https://www.w3.org/TR/SVG/paths.html#PathElement

### El programa Inkscape

Nos permite trabajor con gráficos vectoriales, y guardarlo de forma nativa en ficheros .SVG

* Tutorial sobre el uso de Inkscape
  * Movimientos básicos: zoom, desplazamientos
  * Página
  * Dibujando líneas
  * Seleccionando y moviendo
  * Multilineas
  * **Figuras**: **Trazos** y **relleno**
  * Cambiando el color del trazo y del fondo
  * Figuras abiertas y cerradas
  * Rotación de figuras
  * Editando puntos
  * Práctica: Dibuja un tornillo plano
  * **Concepto**: Eje z (altura)
  * Uso de pag-up, home, end, pag-down
  * Edición de puntos: Añadir. Conectar. Desconectar
  * Puntos y pendientes: Curvas
  * Unir puntos/separarlos
  * **Concepto**: Operaciones booleanas
  * **Conepto**: Agrupar/desagrupar
  * **Concepto** Capas!!
  * **Objeto**: Círculo
  * Ajuste de puntos (Snap!)
  * Relleno con patrón
  * Guías
  * Vectorización manual de imágenes (copiar)

## ¡A Practicar!

Para practicar las diferentes técnicas de dibujo te propongo estos retos. Aprovecha además, para subirlos al repositorio **Mecatrónica-2022-2023**, e incluirlos en tu bitácora (en la wiki)

### Reto 1: Cabeza de un robot

Dibuja esta cabeza de robot, lo más parecida posible (sin usar la técnica de calcado). El dibujo es un boceto, por lo que las dimensiones no importan. Hazlo lo más parecido que puedas, pero las proporciones pueden cambiar

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/Reto-1.png)

Para hacer las **antenas** dibuja primero una en **posición vertical** a partir de la **unión** de un **rectángulo** y un **círculo**. Luego **rótalo**, **cópialo** y aplica una **simetría en el eje y**


### Reto 2: Dibuja un eslabón utilizando guías y ajustes a elementos

Dibuja un eslabón similar a este. Las dimensiones pueden variar, y las proporciones, pero el eslabón debe ser geométricamente perfecto, compuesto por la **unión** de **dos círculos** en los extremos y un **rectángulo** central

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/Reto-2.png)

La clave están en usar **las guías** y **los ajustes a elementos** (snap). Crea un círculo y ajústale dos guías, una vertical y una horizontal que pasen por su centro. Luego ajusta otras dos guías que pasen por la parte superior y por la inferior

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/Reto-2-2.png)

**Copia** el círculo y muévelo al otro extremo. Coloca una **guía vertical** central. Añade el **rectángulo** central

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/Reto-2-3.png)

Aplica una **operación Booleana de Unión**. Coloca dos nuevos círculos encima, que hacen de alojamientos para el eje. **Agrúpalo** todo para que sea un único eslabón

### Reto 3: Eslabón con medidas

Haz este eslabón, de medidas exactas. Añade también las dimensiones y las líneas auxiliares, en una **capa** diferente

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/Reto-3-1.png)

### Reto 4: Cadena cinemática

Dibuja esta cadena cinemática, compuesta por los eslabones del reto 3 (mismas dimensiones). Une unos eslabones con otros utilizando los ajustes a elementos. Coloca el texto en una capa separada

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/Reto-4-1.png)

### Reto 5: Calcando a Peper

En este reto te propongo que crees tu propio robot Peper, usando la técnica de calcado. Esta es la imagen de cómo me ha quedado a mí. Yo no sé dibujar apenas, pero gracias al calcado puedo hacer cosas dignas 😀️

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/Reto-5-1.png) 

Esta es la imagen original para utilizar en el calcado:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/pepper_500x.webp)


## Resumen de tareas a realizar

- [ ] Créate el repositorio **Mecatronica-2022-2023**
- [ ] Créate una wiki en ese repositorio
- [ ] Elige un responsable de tu grupo de trabajo
- [ ] El responsable debe crear el repositorio **Mecatronica-Proyectos**
- [ ] El responsable dede crear la wiki en el repositorio **Mecatronica-Proyectos**
- [ ] Instálate Inkscape
- [ ] Haz los ejemplos de la sesión presencial
- [ ] ¡Haz los retos!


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