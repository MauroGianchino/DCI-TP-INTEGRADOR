## Archivos KiCad ##

Proyecto en KiCad 10, dentro de [proyecto_dci](proyecto_dci):

* `proyecto_dci.kicad_pro`: archivo de proyecto.
* `proyecto_dci.kicad_sch`: esquemático.
* `proyecto_dci.kicad_pcb`: PCB.
* `dci_project_library.kicad_sym`: biblioteca de símbolos propia.
* `dci_project_footprints.pretty/`: biblioteca de huellas propia (jack SJ-43514 y conector JST PH).
* `3D/`: modelos 3D del jack SJ-43514 y del conector JST PH.
* `sym-lib-table` y `fp-lib-table`: tablas de bibliotecas del proyecto.

## Archivos de fabricación ##

Dentro de [fabricacion](fabricacion):

* Gerbers (`.gbr`): capas de cobre (F.Cu, GND, PWR, B.Cu), máscaras, serigrafías, pasta y contorno, con el archivo de trabajo `.gbrjob`.
* Taladrado Excellon: agujeros metalizados (`PTH.drl`) y no metalizados (`NPTH.drl`).
* `BOM.csv`: lista de materiales.
* `proyecto_dci-all.pos`: posiciones de los componentes para el montaje.
* `proyecto_dci.pdf`: esquemático en PDF.
