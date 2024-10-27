# Sesión 14: Tutorial de Kicad

* **Tiempo**: 2h 
* **Objetivos de la sesión**:
  * Mini-tutorial de Kicad
  * Diseñar la placa MECA-LEDs, con 2 LEDs y un conector
  * Aprender la terminología asociada al diseño de PCBs

# Contenido

* [Introducción](https://github.com/myTeachingURJC/Mecatronica/wiki/L14:-Tutorial-de-Kicad#introducci%C3%B3n)  



# Introducción

🚧 TODO 🚧
(DEBUG)

# Dibujando el esquemático

🚧 TODO 🚧
(DEBUG)

* Kicad 8.0.6
* Proyecto nuevo: placa MECA-LEDS
* Empezamos con el esquemático
* File/page settings (o icono parte superior) -> Informacion sobre la placa: autor, fecha...
* Insertar componentes. Icono add simbols
  * LED x 2
  * Conector de 3 pines: Conn_01x03_pin
  * Símbolo GND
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





