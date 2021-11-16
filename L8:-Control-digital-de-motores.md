![]()

# Sesión Laboratorio 8

* **Tiempo**: 2h
* **Fecha**: Martes, 9 de Nov de 2021
* **Objetivos de la sesión**: 
  * TODO

## Contenido 

* [Introducción](#introducci%C3%B3n) 
* TODO
* [Conclusiones](#conclusiones)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

TODO

## Señales PWM

Las señales de PWM tiene dos parámetros: La **frecuencia** y la **anchura del pulso**. La anchura del pulso determina el valor medio de potencia que transmite la señal, y determina su **ciclo de trabajo**. La frecuencia hay que ajustarla en función del medio donde estamos transmitiendo la potencia

Por ejemplo, si queremos controlar la **intensidad de luz** emitida por un LED, la frecuencia debe ser igual o superior a 50Hz para no ver el parpadeo. En el caso de controlar la **potencia que se transmite a un motor** tiene que ser lo suficientemente alta como para que el motor no la pueda seguir, y que responda así a su **valor medio**. Suele ser una buena idea utilizar frecuencias NO audibles para evitar escuchar tonos indeseados 

## Generador de señales PWM

La **estructura general** de un generador de señales PWM está compuesta por dos elementos:

* **Contador del sistema Módulo M**: El parámetro M determina la frecuencia de la señal pwm
* **Un comparador**: Genera la señal binaria de salida comparando el **valor de la anchura** que queremos para el pulso (en ciclos) con el valor actual del contador

### Ejemplo 1: Señal PWM de 50Hz y ciclo del 10%

Se genera una señal PWM de 50Hz y ciclo de trabajo del 10%. La señal se envía al LED0 y se lleva también al analizador lógico para comprobar su funcionamiento

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L08/pwm-01.png)

Esto es lo que obtenemos en el **analizador lógico**

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L08/pwm-02.png)

### Ejemplo 2: LEDs dos intensidades

### Ejemplo 3: LEDs a 8 intensidades con tabla

## Control de Servos

* Servo a dos posiciones

## Motores Paso a paso (PAP)

TODO

## Práctica: Robot diferencial mínimo

* **Configuración**:
  * Dos servos de rotación continua
  * Dos sensores infrarrojos (binarios)
  * Placa con FPGA

Implementaremos un **controlador muy básico**. Cada servo sólo tendrá **3 velocidades**: Parado, adelante y atrás

### Circuito 1: Calibración individual de servos

(Cto-01-calibracion-servos.ice)

Utilizar el circuito de PWM de control de un servo para establecer los valores necesarios para que ambos servos, el izquierdo y el derecho estén en 3 posiciones: Parado, adelante y atrás.

**¡OJO!**: Lo que se considera como **adelante** es el movimiento del servo que hace que el robot avance. Al estar dos los motores en una posición de espejo, el valor que hace que un motor **avance** hará que el otro vaya **hacia atrás**

### Circuito 2: Servo con tabla de velocidades

Para permitir que el servo vaya a **3 velocidades**, utilizaremos una **tabla** (memoria) de **4 posiciones**. La última posición tendrá también el valor de parado. En este circuito colocamos los valores adecuados para cada servo,y comprobamos que funcionan. Cada vez que se aprieta el pulsador se cambia a la siguiente velocidad: 0-1-2-0-1-2...

### Circuito 3: Calibración movimientos del robot

El controlador del servo lo metemos en su propio bloque, para que sea más fácil de integrar en nuestros circuitos. Como parámetro le pasamos la tabla de velocidades. El objetivo ahora es comprobar que el robot puede realizar diferentes movimientos: adelante, atrás y parado

### TODO

* Cto de 3 velocidades: Calibración del robot
* Movimientos temporizados (Tabla de movimientos)
* Control con teclas
* Añadiendo sensores: Calibración
* Implementación de comportamientos: Línea negra

## ¡A practicar!

### Reto 1: Generar notas musicales

Haz los cálculos necesarios para implementar 8 generadores de las frecuencias correspondientes a las notas do-re-mi-fa. Prueba los generadores de manera independiente

### Reto 2: Tocas la escala musical

¿Serías capaz de hacer un circuito que toque las 4 notas musicales anteriores una a continuación de la otra? Cada nota debe durar 1 segundo y luego pasar a la siguiente.

Pista: Pon los 4 generadores en paralelo y usa un multiplexor de 4 a 1 para seleccionar entre ellos

## Resumen de tareas a realizar

TODO

## Conclusiones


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
 
* [Placa Alhambra II: En github](https://github.com/FPGAwars/Alhambra-II-FPGA)  
* [Videoblog. Capítulo 27: FPGA: La placa Alhambra-II](https://github.com/Obijuan/videoblog/wiki/Cap%C3%ADtulo-27:-FPGA:-La-placa-Alhambra-II)  
* [I taller de FPGAs Libres. ETSIT-URJC](https://github.com/myTeachingURJC/2019-I-Taller-FPGAs-Libres-ETSIT-URJC/wiki)  
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)



