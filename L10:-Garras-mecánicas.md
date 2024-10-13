![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/Portada/Portada.png)  

# Sesión 10: Garras Mecáncias

* **Tiempo**: 2h 
* **Objetivos de la sesión**:
  * Entender el funcionamiento mecánico de garras simples
  * Aprender técnicas de implementación de garras

# Contenido

* [Garras pasivas simples](#garras-pasivas-simples)  
* [Autor](#autor)  
* [Licencia](#licencia)
* [Créditos](#cr%C3%A9ditos)
* [Enlaces](#enlaces)

# Introducción

Veremos algunas **estructuras sencillas** que nos permitirán **implementar** nuestras **propias garras**. Además de entender el **funcionamiento** y los **mecanismos implicados**, haremos hincapié en las **técnicas de diseño**. ¿Qué pasos tendría que seguir para implementar mi propia garra?

# Diseñando mi primera garra

¿Cómo diseño mi propia garra? ¿Cómo diseño en general **mecanismos** que hagan cosas?. Una técnica de diseño muy efectiva es **la inspiración en el mundo real**. Nos fijamos en algún **mecanismo del mundo real** que nos resulte interesante. La naturaleza es una gran fuente de inspiración. Es lo que llamamos **Bioinspiración**

En el caso de una **garra** tenemos muchos **animales** en los que fijarnos. Pero no sólo en los que tienene pinzas, como los cangrejos, escarabajos, langostas... Las mandíbulas también son un ejemplo de un elemento que permite **agarrar**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L10/Intro-01-animales-pinzas.svg)  





------



Vamos a estudiar el **mecanismo** de una **garra mecánica simple y pasiva**. Para estudiarlo de una **forma práctica**, y tener **intuición** sobre su cinemática, usaremos el **banco de trabajo Sketcher** de Freecad, que nos permite añadir y quitar restricciones a los diseños, para entender su **cinemática**

## Análisis previo

Las pinzas mecánicas más simples son las formadas por **2 dedos** que se abren y cierran, permitiendo agarrar objetos por **presión**. Iniciamos este estudio observando una de **nuestras manos**. Apoyamos el **dedo pulgar** sobre una mesa y movemos el **dedo índice** hacia el pulgar, generando un movimiento de pinza

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/pinza-simple-01.gif)

-----

* Foto del escarabajo Lucanus cervus, By Didier Descouens - Own work, CC BY-SA 4.0, https://commons.wikimedia.org/w/index.php?curid=25239625  
* Foto de la langosta americada. De OAR/National Undersea Research Program (NURP). - NOAA Photo Library: nur01521, Dominio público, https://commons.wikimedia.org/w/index.php?curid=17967759  
* Animación de la mecánica de la queda de los artrópodos. By Junnn11 - Own work, CC BY-SA 4.0, https://commons.wikimedia.org/w/index.php?curid=116808085
* Foto de cangrejo: De Patrick Verdier, Free On Line Photos - Photo: http://www.folp.free.fr/Open.php?getTabSigIdeImg=1862&getModeGrdFormat=1Description: http://www.folp.free.fr/AddComment.php?getTabComIdeImg=1862, Copyrighted free use, https://commons.wikimedia.org/w/index.php?curid=5635134  
* Cocodrilos del Nilo. De Dewet - Trabajo propio, CC BY-SA 2.0, https://commons.wikimedia.org/w/index.php?curid=66978


