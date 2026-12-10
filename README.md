## Trabajo práctico final de la asignatura DCI ##
Este repositorio contiene el trabajo práctico final para la asignatura de Diseño de Circuitos Impresos de la carrera de posgrado de FIUBA.

* Autor: Ing. Mauro Ariel Gianchino
* Título corto del trabajo: Réplica del módulo Adafruit TLV320DAC3100: DAC I2S con salida de auriculares y parlante
* Descripción:  Réplica en KiCad del módulo Adafruit TLV320DAC3100 I2S DAC with Headphone and Speaker Out (PID 6309). El circuito recibe audio digital por I2S (BCLK, WSEL, DIN) y lo convierte, con el códec TLV320DAC3100 de Texas Instruments, en audio analógico: salida estéreo para auriculares de 16 Ω con acople AC y salida mono clase D para parlante de 4–8 Ω (hasta 2,5 W sobre 4 Ω alimentado con 5,5 V, unos 2 W con 5 V). Se configura por I2C, genera MCLK internamente con una PLL desde BCLK, y admite headset con micrófono (jack TRRS con detección). Se alimenta con 3–5 V y expone sus señales en dos headers. El objetivo del TP es rediseñar esquemático y PCB de forma nativa en KiCad, aplicando las pautas de la asignatura (IPC, reglas de fabricación relajadas, límites de fabricantes locales). El resultado debe ser un primer prototipo fácil de ensamblar y retrabajar.
* Cursada: OCT-NOV-DIC 2026


![Vista 3D de la placa](doc/imagenes_pcb_3d/placa_3d.png)

| Cara superior | Cara inferior |
|---|---|
| ![Cara superior](doc/imagenes_pcb_3d/placa_top.png) | ![Cara inferior](doc/imagenes_pcb_3d/placa_bottom.png) |


## Resumen del PCB ##
* Dimensiones: 43 × 40 mm, con esquinas redondeadas.
* Capas: 4 (señales, GND, alimentación, señales).
* Componentes en la cara superior, SMD y de orificio pasante.
* Fabricante de referencia: Mayer. Comparación de límites en [doc/fabricantes.md](doc/fabricantes.md).
* Herramienta: KiCad 10.


## Estado del proyecto ##
- [x] Propuesta
- [x] Esquemático
- [x] Asociación de huellas y modelos 3D
- [x] Posicionamiento
- [x] Ruteo y DRC
- [ ] Documentación final (notas y cotas del PCB, checklist del PCB, BOM, gerbers)


## Estructura del repositorio ##
* [doc](doc): documentación propia: [propuesta](doc/propuesta/README.md), revisiones y comparación de fabricantes.
* [info](info): hojas de datos de los componentes principales.
* [pcb](pcb): proyecto KiCad (esquemático, PCB, bibliotecas propias y modelos 3D).


## Licencia de este trabajo ##
Este trabajo es una obra derivada (adaptación) del diseño de PCB del módulo *Adafruit TLV320DAC3100 I2S DAC with Headphone and Speaker Out*, publicado por Adafruit Industries en https://github.com/adafruit/Adafruit-TLV320DAC3100-I2S-DAC-PCB bajo la licencia Creative Commons Attribution-ShareAlike 3.0 Unported (CC BY-SA 3.0). El diseño original fue modificado.

Conforme a la cláusula ShareAlike, esta adaptación se distribuye bajo la misma licencia, **CC BY-SA 3.0 Unported**. El texto completo está en el archivo [license.txt](license.txt) de la raíz de este repositorio (también disponible en https://creativecommons.org/licenses/by-sa/3.0/legalcode).
