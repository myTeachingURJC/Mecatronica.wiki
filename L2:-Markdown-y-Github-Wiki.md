![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/Portada/Portada.png)  

# Sesión Laboratorio 2

* **Tiempo**: 2h
* **Fecha**: Martes, 20 de Septiembre de 2022
* **Objetivos de la sesión**: 
  * Familiarzarse con el formato Markdown
  * Manejo de la wiki de github
  * ¡Practicar!

## Contenido 

* [Introducción](#introducci%C3%B3n)  
* [Repositorios de trabajo](#repositorios-de-trabajo)  
  * [Repositorio del grupo: Mecatronica-Proyecto](#repositorio-del-grupo-mecatronica-proyecto)  
  * [Repositorio Personal: Mecatronica-2022-2023](#repositorio-personal-mecatronica-2022-2023)  
* [Parte I: Introducción a los lenguajes de marcado](#parte-i-introducci%C3%B3n-a-los-lenguajes-de-marcado)  
  * [Lenguajes y metalenguajes](#lenguajes-y-metalenguajes)  
  * [Metalenguajes](#metalenguajes)  
  * [Procesamiento automático](#procesamiento-autom%C3%A1tico)  
  * [Sintaxis del marcado: Etiquetas](#sintaxis-del-marcado-etiquetas)  
  * [Lenguajes de marcas simplificados o ligeros](#lenguajes-de-marcas-simplificados-o-ligeros)  
* [Parte II: Markdown y wiki](#parte-ii-markdown-y-wiki)  
  * [Markdown](#markdown)  
* [¡A practicar!](#a-practicar) 
* [Resumen de tareas a realizar](#resumen-de-tareas-a-realizar)  
* [Conclusiones](#conclusiones)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

En esta sesión aprenderemos a manejar la **Wiki de Github** usando el lenguaje de markado **Markdown**

Usaremos la wiki con **dos propósitos**:
* La creación de tu **Bitácora personal**: Es con la que se evaluará tu trabajo personal en la asignatura, junto con el repositorio
* **Documentación** del proyecto en grupo

## Repositorios de trabajo

En la asignatura trabajaremos con **dos repositorios**: El **repositorio del proyecto** y un **repositorio personal**. Ambos serán **públicos**

### Repositorio del grupo: Mecatronica-Proyecto

El **proyecto de mecatrónica** lo realizarás con tu **grupo de trabajo** en un **repositorio público de Github**. Primero debéis elegir a un **representante** de vuestro grupo de trabajo

* El **representante** de cada grupo deberá **crear** el repositorio: **Mecatronica-Proyecto**. En ese repositorio se almacenarán todos los ficheros del proyecto (dibujos, imágenes, archivos 3D, código...)

* El **representante** del grupo deberá dar **permisos de escritura** en ese repositorio a **todos** los **miembros de su grupo de trabajo**, para que puedan hacer sus *commits* directamente (Los miembros también pueden hacer un *fork* y emitir *pull-request*, pero es más rápido y fácil si envían directamente los commits)

* La **memoria del proyecto** se realizará en formato **markdown** en la wiki del proyecto

* El **representante deberá crear** la wiki, y dar permisos al resto de miembros de su grupo para editarla

* En la **página principal de la wiki** deberá figurar también la información de todos los miembros del grupo, con los enlaces a sus cuentas de github

### Repositorio personal: Mecatronica-2022-2023

Cada uno de los miembros (incluido el representante) deberán **crear un repositorio** personal llamado **Mecatronica-2022-2023**. Este repositorio también será **público**, y en él se irán subiendo todos los archivos relativos a las pruebas/experimentos que cada uno realiza para aprender o practicar

En este repositorio se debe crear otra **wiki** que alojará la **bitácora de trabajo personal** de cada uno: dibujos, diseños, ... en general la **evolución personal** dentro del proyecto. Las bitácoras son **documentos personales** y por tanto el lenguaje puede ser coloquial y poco preciso. Dan una idea cómo has ido **evolucionando** en el proyecto: qué cosas estás aprendiendo, qué diseños estás haciendo, qué errores se han producido y cómo se han solucionado. Todo esto a título personal. Muchos de estos elementos luego se utilizarán en la memoria final del proyecto (en el repositorio Mecatronica-Proyecto)

El objeto de esta bitácora, además de servir de documentación, es la de **practicar el uso de las wiki** y el **Markdown**. ¡La única manera de aprender es practicando!

# Parte I: Introducción a los Lenguajes de marcado

Antes de empezar con el lenguaje **markdown** vamos a presentar su contexto, y tener una idea más precisa del **ecosistema de los lenguajes de marcado** 

## Lenguajes y Metalenguajes

Para **describir** o **explicar** un proyecto en ingeniería utilizamos un **lenguaje** humano, como por ejemplo el Español (pero podría ser también el Inglés). Usando este lenguaje podemos escribir un **documento técnico**

Imaginemos que estamos escribiendo un **documento técnico** para describir nuestro último robot. Este es uno de los fragmentos:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/Intro-01.png)

**Observamos** varias cosas:

* El documento tiene una **estructura**. Tiene un **apartado**, numerado como 1, y dentro hay un **sub-apartado**, denotado por 1.1 y a su vez, dentro de este hay un **párrafo**
* Hay palabras especiales, que se han resaltado frente a otras. Aparecen con un estilo diferente: negrita
* El apartado y el subapartado están numerados. Además de establecerse un orden, estos números nos permiten **referenciar** esos elementos. Así, en otras partes del documento podemos mencionar el apartado 1, el sub-apartado 1.1, etc...

## Metalenguajes

Imaginemos ahora que este documento lo queremos escribir a través de **otra persona**, dictándoselo, o a través de **una máquina** con reconocimiento de voz, como Alexa. Si queremos obtener un resultado similar al anterior, **no** podemos meramente leer el texto tal cual. Es decir, **NO** funcionaría si decimos esto:

> "Uno punto estructura mecánica está formada por las siguientes partes dos puntos chásis, cubierta y ruedas uno punto uno Chásis el chásis está diseñado para ser impreso en 3D punto consiste en una base hexagonal con dos vaciados rectangulares para el alojamiento de los motores..."

No funciona porque tenemos que añadir **más información**, no sólo el texto a escribir. Tenemos que explicar o indicar a **qué categoría** pertenece cada palabra (apartado, sub-apartado, párrafo), o **qué atributos** tiene esta palabra (negrita, cursiva) por ejemplo

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/lenguajes-01.png)

Cuando **usamos un lenguage** para **describir** otro **lenguaje** o hablar sobre él, lo denominamos **metalenguaje**. Así, para obtener un documento como nosotros queremos tendríamos que decir algo como lo siguiente. Entre paréntesis se incluyen las **palabras nuevas**, que **NO forman parte del texto** que queremos escribir. Son las **palabras del metalenguaje**

> "(*Alexa comienza un documento nuevo*) (*Apartado 1*) Estructura mecánica (*Párrafo*) Está formada por las siguientes partes: (*Activa negrita*)Chásis, cubierta y ruedas(*Desactiva negrita*) (*Sub apartado 1.1*) Chásis (*Párrafo*) El chásis está diseñado para ser (*Activa negrita*) impreso en 3D. Consiste en una (*Activa negrita*)base hexagonal(*Desactiva negrita*) con dos vaciados rectangualres..."

Las **nuevas palabras** que hemos añadido, **NO** tienen nada que ver con el documento técnico. **No** forman parte de este documento técnico. No se usan para describir nuestro robot ni aportar información técnica. Se usan para **describir** cómo representar **las palabras** del documento técnico: cada una, según su posición, con un **estilo diferente**

Así, las palabras y frases que **hemos tenido que añadir** para que una persona o una máquina (Alexa) nos escriba el documento técnico por nosotros son:

* **Comienza un documento nuevo**
* **Apartado x**
* **Sub-apartado x**
* **Párrafo**
* **Activa negrita**
* **Desactiva negrita**

Estas palabras forman nuestro **Metalenguaje**. Es nuestro **LENGUAJE DE MARCADO**, que nos permite hablar sobre el texto de nuestro interés. Con este ejemplo del dictado hemos visto que **ESTAMOS OBLIGADOS** a que **existan** estos metalenguajes, o de lo contrario no podríamos tener la posibilidad de desarrollar tecnología para que una máquina escriba o procese documentos por nosotros

## Procesamiento automático

Disponer de un documento descrito con un **lenguaje de marcado** nos permite **crear** una **estructura de datos** en **árbol** para representarlo. Esto permite que **otros programas** puedan **recorrer** este árbol para **analizar** todas sus partes y procesarlas

En una **primera fase**, un **analizador síntáctico** lee el documento y crea la **estructura de árbol**, siempre y cuando la sintáxis del documento sea **correcta**. En caso de no serlo el analizador reporta un error

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L02/lenguajes-02.png)

En una **segunda fase**, este árbol se le pasa a otro programa para que lo recorra y procese la información. Ejemplos de procesado automático sería la generación de una tabla de contenidos, la traducción a otro lenguaje (como HTML, PDF...), su representación en un dispositivo, etc.

## Sintaxis del marcado: Etiquetas

La **sintaxis** usada para dotar de **estructura** a los documentos depende del **lenguaje de marcado** empleado. En lenguajes como *GML*, *SGML*, *XML*, *HTML*, *XHTML*, etc se utilizan **etiquetas** para delimitar las zonas del documento. Típicamente las etiquetas (*tags*) se escriben usando una **palabra** situada entre los **símbolos `<` y `>`**. Hay una etiqueta para **comenzar** el nuevo bloque, y otra para terminarlo:

* Etiqueta de **comienzo** de bloque: `<nombre>`
* Etiqueta de **final** de bloque: `</nombre>`

Para dar **estructura** a nuestro **ejemplo**, podríamos **definir** las siguientes **etiquetas**:

* **Documento**: `<documento>` y `</documento>`
* **Apartado**: `<apartado>` y `</apartado>`
* **Sub-apartado**: `<subapartado>` y `</subapartado>`
* **Párrafo**: `<parrafo>` y `</parrafo>`
* **Negrita**: `<negrita>` y `</negrita>`

Usando estas etiquetas, nuestro **documento ejemplo** lo escribiríamos así:

```xml
<documento>
  <apartado>1. Estructura mecánica
    <parrafo>
      Está formada por las siguientes partes: <negrita>chásis</negrita>, 
      <negrita>cubierta</negrita> y <negrita>ruedas</negrita>
    </parrafo>
    <subapartado>1.1 Chásis
      <parrafo>
        El chásis está diseñado para ser <negrita>impreso en 3D</negrita>. 
        Consiste en una <negrita>base hexagonal</negrita> con dos vaciados rectangulares para el 
        <negrita>alojamiento de los motores</negrita>...
      </parrafo>
    </subapartado> 
  </apartado>
</documento>
```

## Lenguajes de marcas simplificados o ligeros

Muchas veces utilizamos los lenguajes de marcado (XML o HTML) para **escribir documentación**. Es decir, les damos una **estructura** para poder modificar su **presentación**: que aparezca letras resaltadas en negritas, que las letras de los títulos sean más grandes, etc... En estos casos los lenguajes de marcado se hacen **pesados** y **oscuros**. Y no aportan apenas ventajas

Por ello, han aparecido los **lenguajes de marcas ligeros**. Son los que usan por ejemplo en la **Wikipedia**, o en el texto que estás leyendo en esta **wiki**. El lenguaje que vamos a utilizar es [markdown](https://es.wikipedia.org/wiki/Markdown)

# Parte II: Markdown y Wiki

En esta parte describimos el **lenguaje Markdown** y lo utilizaremos para crear **nuestra primera wiki**

## Markdown

El [Markdown](https://es.wikipedia.org/wiki/Markdown) es un lenguaje de marcado ligero, utilizado en los ficheros **Readme.md** de github, y también para escribir documentos en su **wiki** (Es lo que haremos en esta asignatura). Su sintáxis es **muy ligera** y espartana, lo que hace que se aprenda **MUY RÁPIDAMENTE**. Es un lenguaje que se ha popularizado muchísimo para escribir las documentaciones e instrucciones de nuestros programas

TODO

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

## ¡A Practicar!


### Reto 1: 



## Resumen de tareas a realizar

- [ ] Créate el repositorio **Mecatronica-2022-2023** en tu cuenta personal de github
- [ ] Créate una wiki en el repositorio **Mecatrónica-2022-2023**. Ahí estará tu bitácora personal
- [ ] Elige un responsable de tu grupo de trabajo
- [ ] El responsable debe crear el repositorio **Mecatronica-Proyectos**
- [ ] El responsable dede crear la wiki en el repositorio **Mecatronica-Proyectos**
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

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)