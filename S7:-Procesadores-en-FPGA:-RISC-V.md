![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S07/Portada/Portada.png)  

# Sesión 7: Procesadores en FPGA: RISC-V

* **Tiempo**: 2h 
* **Fecha**: Lunes, 29 de Noviembre de 2021
* **Objetivos de la sesión**:
  * TODO

## Contenido

* [Introducción](#introducci%C3%B3n) 
* [El computador FemtoRV](#el-computador-femtorv)  
  * [Mapa de memoria](#mapa-de-memoria)  
* TODO
* [Autor](#autor)  
* [Licencia](#licencia)
* [Créditos](#cr%C3%A9ditos)
* [Enlaces](#enlaces)

## Introducción

Los procesadores son **circuitos digitales**, y como tales, los podemos meter dentro de una FPGA. Frente a los procesadores construidos directamente en el Chip, están los **soft-cores** o **procesadores blandos** que se sintetizan en la FPGA. Esto permite que se puedan diseñar en comunidad, y **compartirlos** de forma similar al **software libre**

Hay muchos procesadores listos para usar en la FPGA: Z80, AVR (Arduino), 6800... nosotros vamos a utilizar un **RISC-V** de 32-bits (RV32I)

## El computador FemtoRV

Los **computadores** están formados por un **procesador**, que ejecuta instrucciones, una **memoria**, que almacena las instrucciones y los datos y las **unidades de Entrada/Salida** para comunicarse con el exterior. Además necesitan componentes digitales adicionales para combinar todos esos elementos (se conoce como la **glue logic**, lógica pegamento)

Cuando todos estos elementos se meten dentro de un chip (o de una FPGA), lo denominamos **System on Chip** (Soc, Sistema en un chip)

Vamos a construir un **computador MUY SIMPLE** para entender su funcionamiento. Utilizaremos como procesador el [FemtoRV](https://github.com/BrunoLevy/learn-fpga) creado por [Bruno Levy](https://github.com/BrunoLevy), al que le añadiremos el resto de componentes. Este es el esquema:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S07/femtorv-01.png)

En nuestro **SOC** tenemos los siguientes elementos:

* **Procesador**: Un RISC-V de 32 bits (RV32I). Utilizaremos el [FemtoRV](https://github.com/BrunoLevy/learn-fpga) creado por [Bruno Levy](https://github.com/BrunoLevy). Es un core completo, pero muy minimalista y que ocupa pocos recursos en la FPGA (Menos de 1000 bloques lógicos). Frecuencia de funcionamiento máxima: **50Mhz**. Nosotros los utilizaremos a **12Mhz**
* **Memoria para el código**: 4KiB (Espacio para 1K instrucciones aproximadamente).
* **Sin memoria RAM**: No usaremos variables. Haremos programas pequeños usando directamente los registros del RISC-V
* **Periféricos**
  * **Puerto de salida** de 8 bits
  * **Puerto de entrada** de 8 bits
* **Lógica de seleción**. Lógica adicional para el mapeo de los recursos (memoria y puertos), y gestión del bus de entrada del procesador

### Mapa de memoria

La memoria de código (ROM) comienza en la **dirección 0** y llega hasta la **0xFFF** (4KiB). El resto bloques de 4KiB hasta llegar a las 16Kib (dirección  0x8000) están sin usar. Excepto las direcciones `0x7F00` y `0x7F04` que se corresponden con el **puerto de salida**  y el **puerto de entrada**, ambos de 8 bits

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/S07/femtorv-02.png)

### El procesador FemtoRV

TODO

### Memoria ROM

TODO

### Puerto de salida

TODO

### Glue Logic

TODO

### Implementación en Icestudio

## TODO

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Créditos

* [Bruno Levy](https://github.com/BrunoLevy). Es el autor del FemtoRV. Muchísimas gracias por publicarlo con licencia libre y compartir el conocimiento

# Enlaces

* [FemtoRV]()
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
