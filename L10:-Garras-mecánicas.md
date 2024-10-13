![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S03/Portada/Portada.png)  

# Sesión 10: Garras Mecáncias

* **Tiempo**: 2h 
* **Objetivos de la sesión**:
  * Entender el funcionamiento mecánico de garras simples
  * Aprender técnicas de implementación de garras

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

Veremos algunas **estructuras sencillas** que nos permitirán **implementar** nuestras **propias garras**. Además de entender el **funcionamiento** y los **mecanismos implicados**, haremos hincapié en las **técnicas de diseño**. ¿Qué pasos tendría que seguir para implementar mi propia garra?

## Pinzas simples pasivas

Vamos a estudiar el **mecanismo** de una **garra mecánica simple y pasiva**. Para estudiarlo de una **forma práctica**, y tener **intuición** sobre su cinemática, usaremos el **banco de trabajo Sketcher** de Freecad, que nos permite añadir y quitar restricciones a los diseños, para entender su **cinemática**