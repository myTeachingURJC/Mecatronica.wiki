# Sesión 14: Tutorial de Kicad

* **Tiempo**: 2h 
* **Objetivos de la sesión**:
  * Mini-tutorial de Kicad
  * Diseñar la placa MECA-LEDs, con 2 LEDs y un conector
  * Aprender la terminología asociada al diseño de PCBs

# Contenido

* [Introducción](https://github.com/myTeachingURJC/Mecatronica/wiki/L14:-Tutorial-de-Kicad#introducci%C3%B3n)  
* [Creando el proyecto MECA-LEDS](#creando-el-proyecto-meca-leds)  
* [Dibujando el esquemático](#dibujando-el-esquem%C3%A1tico)  
  * [Abriendo el editor de esquemáticos](#abriendo-el-editor-de-esquem%C3%A1ticos)  
  * [Configuración de la página](#configuraci%C3%B3n-de-la-p%C3%A1gina)  
  * [Navegando por la hoja](#navegando-por-la-hoja)  
  * [Insertando los componentes](#insertando-los-componentes)  
    * [Componente LED](#componente-led)  
    * [Componente Conn_01x03_Pin](#componente-conn_01x03_pin)  
    * [Componente GND](#componente-gnd)  
  * [Editando componentes](#editando-componentes)  
    * [Editando el conector J1](#editando-el-conector-j1)  
    * [Editando los LEDs D1 y D2](#editando-los-leds-d1-y-d2)  
    * [Editando GND](#editando-gnd)  
  * [Tirando cables](#tirando-cables)  

# Introducción

Vamos a aprender a diseñar un **PCB** muy sencillo: la placa **MECA-LEDs** que sólo tiene 2 LEDs y un conector. Utilizaremos la herramienta [Kicad](https://www.kicad.org/) (Versión 8). Por el camino aprenderemos la terminología y las ideas fundamentales de diseño de PCBs

Para seguir este tutorial asegúrate que tienes **INSTALADO KICAD 8**, y que arranca bien. [Sigue las instrucción de la sesión anterior](https://github.com/myTeachingURJC/Mecatronica/wiki/L13:-PCBs:-Placas-de-circuito-impreso#puesta-en-marcha-de-kicad)

Este es nuestro punto de partida:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L13/Kicad-03-main.png)  

# Creando el proyecto MECA-LEDS

Lo primero es **crear un proyecto nuevo**. Pinchamos en el icono **New project**, o en **File/New project**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/New-project-01.png)  

En la ventana que aparece escribimos el nombre del proyecto: **MECA-LEDS**. Navegamos al directorio donde lo queremos alojar. En mi caso lo pongo dentro del directorio **Develop**, que cuelga de mi **HOME**. Por último pinchamos en **SAVE**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/New-project-02.png)  

Se crea el proyecto nuevo dentro de la **carpeta MECA-LEDS** situada en el path donde hemos creado el proyecto. En la parte inferior se puede ver el path completo

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/New-project-03.png)  

Detro del directorio de nuestro proyecto (MECA-TEST) encontramos **3 ficheros**:

* **MECA-LEDS.kicad_pro**: Projecto de Kicad
* **MECA-LEDS.kicad_sch**: Esquemático de la placa
* **MECA-LEDS.kicad_pcb**: PCB de la placa

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/New-project-04.png)  

Todos los **ficheros** son de **texto**. Y como tales los podemos abrir con cualquier **editor de textos**, como por ejemplo **vscode**. En este ejemplo podemos ver el fichero de proyecto **MECA-LEDS.kicad_pro** abierto. El formato es **JSON**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/New-project-05.png)  

Esto es muy importante, porque en cualquier momento se pueden **editar**, sin necesidad de utilizar Kicad. Y también se pueden **crear herramientas** para realizar **automatizaciones** fácilmente. Y por supuesto, te garantiza que **NUNCA PERDERÁS INFORMACION**. Estos ficheros siempre se podrán leer

# Dibujando el esquemático

El primer paso es **dibujar el esquemático** de la placa. Ya lo conocemos porque lo hicimos en la sesión anterior, dibujándolo en "papel". Ahora lo tenemos que pasar a **Kicad** para crear el PCB a partir de él

Lo ponemos aquí como recordatorio. Está formado por **2 LEDs** y un **conector de 3 pines**:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L13/Path2PCB-01-esquematico.svg)  

## Abriendo el editor de esquemáticos

Desde la pantalla principal de Kicad hacemos doble click sobre el **esquemático**, para abrir el **editor de esquemáticos**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-page-settings-01.png)  

Si es **la primera vez** que lo ejecutamos nos aparece una **pantalla de configuración** de la bibliotecas. Dejamos la opción que viene marcada por defecto y **pinchamos en OK**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-page-settings-02.png)  

Se abre el **editor de esquemáticos** de Kicad, que inicialmente está en blanco

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-page-settings-03.png)  

## Configuración de la página

Primero configuramos la página del esquemático, para determinar su tamaño y añadir información: Título, fecha, etc... Pinchamos en el icono que dice **Page settings**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-page-settings-04.png)  

Se abre la ventana con el **formulario** para meter la información de la página. La escribimos y pinchamos en **OK**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-page-settings-05.png)  

La información que hemos escrito nos aparece en el **cajetín** de la esquina inferior derecha

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-page-settings-06.png)  

## Navegando por la hoja

Antes de dibujar el esquemático vamos a **navegar por la hoja**, para tener soltura. Con la **rueda del ratón** hacemos **Zóom** para acercar o alejar. Se hace siempre hacia la posición del cursor

Acercamos el cursor al **cajetín** y hacemos **zoom para acercarnos**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-navigation-01.png)  

Vemos mejor los detalles del cajetín. Si queremos volver a ver la página completa pinchamos en el icono **Zoom to fit** (o pulsamos la tecla HOME)

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-navigation-02.png)  

La **navegación** se hace muy **rápidamente** utilizando la rueda del ratón y moviendo el cursor a las diferentes zonas, como se muestra en esta **animación**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-navigation-03.gif)  

Si dejamos apretada la **rueda del ratón** y lo arrastramos, logramos **desplazarnos** por el esquema en la dirección en la que nos movemos. El funcionamiento lo vemos en esta animación: 

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-navigation-04.gif)  

## Insertando los componentes

El siguiente paso es añadir **los símbolos** de los componentes del esqsuemático, para después unirlos con cables. Tenemos que añadir 3 tipos de componentes: los **LEDs**, el **conector** y el **símbolo de GND**

Para **insertar componentes** hay que pinchar en el icono que dice **Add simbols** en la barra vertical de la parte derecha

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-add-component-01.png)  

Si es la primera vez que usamos Kicad, nos volverá a aparecer otro mensaje sobre las librerías. Dejamos marcada la opción por defecto y pinchamos en OK

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-add-component-02.png)  

Se nos abre la ventana para **seleccionar el componentes** que queramos

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-add-component-03.png)  

### Componente: LED

Hay que insertar **2 LEDS**. Empezamos por el primero. Escribimos **LED** en la parte superior para buscar todos los símbolos que hay en la biblioteca relacionados con los LEDs

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-add-component-04.png)  

Hemos tenido suerte y el que buscamos aparece el primero. Lo seleccionamos y pinchamos en **OK**. Volvemos al esquemático y nos aparece el componente junto al cursor. Lo movemos hasta dejarlo en la posición que queremos

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-add-component-05.png)  

Y apretamos el **botón izquierdo** del ratón. El componente se queda en su sitio. Como está seleccionado, en la parte izquierda vemos toda su información

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-add-component-06.png)  

Si apretamos en el icono que dice **Zoom objects** nos aparece el componente ocupando toda la pantalla

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-add-component-07.png)  

Vemos que aparece el texto **D1**. Este valor es su **referencia**. Cada componente que insertemos tiene una **referencia única**. Típicamente se utiliza **una letras** seguida de **números**. Para los LEDs, como son en realidad diodos, se suele utiliza la letra **D**, seguida de un **Número**. Como es el primer LED insertado, se usa el número **1**

Repetimos el proceso para añadir **el segundo LED**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-add-component-08.png)  

Lo colocamos en otra parte de la hoja, por ejemplo debajo del LED anterior. La referencia que tiene asignada es **D2**. Por defecto estas referencias se añaden secuencialmente: D1,D2,D3...

### Componente: Conn_01x03_Pin

Insertamos el **conector macho de 3 pines**. Pinchamos en el icono de insertar símbolos y tecleamos "Conn_". Nos aparecen todos los tipos de conectores disponibles. Seleccionamos **Conn_01x03_Pin** y pinchamos en OK

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-add-component-09.png)  

Lo colocamos a la izquierda de los LEDs. La referencia que tiene es **J1**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-add-component-10.png)  

Los conectores tienen un **número para identificar** cada unos de sus **pines**, comenzando por 1. Estos números los vemos en el propio símbolo del componente: 1, 2 y 3. Esta información es muy importante, porque cada pin llevará una **señal diferente**, que tenemos que **identificar**

### Componente: GND

Por último añadimos el componente **GND**, que es la referencia de tensión (Tensión de 0v). Buscamos por **GND**, lo seleccionamos y pinchamos en OK

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-add-component-11.png)  

Colocamos el componente a la derecha de los LEDs

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-add-component-12.png)  

### Editando componentes

Los componentes colocados los podemos **mover** y **rotar**, para posicionarlos exactamente como queremos. También podemos modificar sus propiedades

Vamos a dejar los componentes en **posiciones** y **orientaciones** similares a las mostradas en el **esquemático original**:

![](https://github.com/myTeachingURJC/Mecatronica/raw/main/wiki/L13/Path2PCB-01-esquematico.svg)  

#### Editando el conector J1

Comenzamos por el **conector J1**. Lo vamos a **rotar** para que quede en posición vertical. Lo **seleccionamos**, pinchando en el componente con el **botón izquierdo** del ratón. Sabemos que está correctamente seleccionado si **se ponen en azul TODOS los elementos** del componente: Referencia, nombre, pines... Esto es importante porque se pueden seleccionar atributos aislados. No es nuesdtro caso

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-edit-component-01-J1.png)  

Apretamos el **botón derecho** para desplegar las opciones que tiene. Si por error hemos seleccionado sólo una de las propiedades, el menú que aparece será diferente al mostrado en esta figura

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-edit-component-02-J1.png)  

Seleccionamos la opción **Transform selection** y luego **Rotate Clockwise** para realizar una rotación en sentido horario. Así es como queda nuestro componente:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-edit-component-03-J1.png)  

Esta operación de rotación se puede realizar **más rápidamente** seleccionando el componente y **apretando la tecla** `R` las veces necesarias para colocarlo en la orientación requerida

El componente también lo podemos mover de la misma manera que antes: Lo seleccionamos, apretamos el **botón derecho** del ratón y le damos a la opción **MOVE**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-edit-component-04-J1.png)  

Colocamos el conector alineado con el LED superior

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-edit-component-05-J1.png)  

El **movimiento** de componentes se usa con mucha frecuencia por lo que se puede hacer de manera más rápida seleccionando el componente y apretando la tecla `M`. A partir de ahora lo haremos así

Para que el esquemático quede más limpio, vamos a **ocultar** el nombre del componente. No queremos que aparezca: "Conn_01x03_Pin". Seleccionamos SOLO esa etiqueta:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-edit-component-06-J1.png)  

En el panel de la izquierda vemos las propiedades de este texto. Desmarcamos la opción **Visible** para que se oculte

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-edit-component-07-J1.png)  

Finalmente movemos la referencia **J1** para que está más cerca del conector. Seleccionamos el texto **J1**, apretamos la tecla 'M' y posicionamos el texto

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-edit-component-08-J1.png)  

Nuestro conector **J1** ya está listo

#### Editando los LEDs D1 y D2

Empezamos por el LED D1. Para que sea igual que en el esquemático de referencia, vamos a cambiar su orientación para que apunte hacia la derecha. Tenemos que aplicar la transformación **Mirror**. Seleccionamos el LED, apretamos el **Botón derecho** del ratón y pinchamos en la opción **Transform Selection/Mirror horizontally**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-edit-component-09-D1.png)  

Se cambia la orientación y el LED D1 apunta ahora hacia la derecha. Sólo se cambia la orientación del símbolo. El texto permanece en su orientación normal, para poder leerlo

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-edit-component-10-D1.png)  

El texto `LED` lo hacemos invisible, porque ya sabemos que es un LED al ver el símbolo. No necesitamos que aparezca el texto. Y la referencia **D1** la movemos para que está más cerca del símbolo. Esto ya lo sabemos hacer (es igual que antes). Así es como queda:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-edit-component-11-D1.png)  

Repetimos para el LED **D2**, y aprovechamos para mover los LEDs y dejarlos más juntos

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-edit-component-12-D2.png)  

#### Editando GND

Editamos la etiqueta **GND** para ponerla más cerca del símbolo

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-edit-component-13-GND.png)  

En el esquemático de referencia tenemos 2 símbolos de GND. Así que hacemos **Copy & Paste** y lo situamos debejo del pin 1 del conector **J1**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-edit-component-14-GND.png)  

### Tirando cables

Llega el momento de **unir eléctricamente** los compoentes. Usamos la herramienta **Wire**. Primero pinchamos en el icono para tirar cables. El cursor nos cambia, indicando que estamos en modo de **tirar cables**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-Wire-01.png)  

Nos fijamos que todas las patas de los componentes tienen un **círculo**. Eso nos indica que es el **Punto de conexión** con otros componentes. Vamos tirar el primer cable uniendo el **pin 1** del conector **J1** con la pata izquierda del LED **D1**

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-Wire-02.png)  

Pinchamos en el **primer punto** (izquierdo) y nos vemos hacia el punto de la derecha. Aparece un **cable verde**:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-Wire-03.png)  

Ahora pinchamos en el **segundo punto** (derecha) para finalizar el cable. Esto es lo que nos queda:

![](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L14/SCH-Wire-04.png)  

Tenemos nuestras dos primeras **patas** de dos componentes unidas

🚧 TODO 🚧  
(DEBUG)

* Cablear: Símbolo Add wire
* Comprobar circuito (ERC): Pinchar en icono
* Sale el error: Error: Input Power pin not driven by any Output Power Pins  
* Añdir PWR_FLAG
* Volver a pasar las reglas ERC: todo ok
* Añadir footprints a componentes (Doble click en componentes)
  * Propiedad Footprint
  * LED: LED_D3.0mm
  * Connector: Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical
* Empezamos el PCB!!
* Page setting (icono) -> Información sobre la placa
* Update PCB from schematics (icono) -> Se importan los componentes
* Hacer el placement: colocamos los componentes
* Definiendo el tamaño de la placa --> Capa Edges cut
* Ajustes estéticos
* Rutado de la placa: Solo cara de abajo (Botton)
* Comprobación de placa (DRC)
* Ajustar tamaño de pistas
* Plano de masa
* Origen de la placa: Place Grid origin
* Origen de taladros

# Otros
* Directorios de kicad
  * ~/.config/kicad
  * ~/.local/share/kicad
  * Modelos 3D: ~/.local/share/kicad
* Modelos 3D para MECA-LEDS: [meca-leds-3dmodels.zip](https://github.com/myTeachingURJC/Mecatronica/raw/refs/heads/main/wiki/L14/Download/meca-leds-3dmodels.zip)   




