# InverterAUece
Repository contains files for the inverter made in connection with RHODaS. 
This repository contains relevant files for the inverter, dc link and lcl filter. 
This repository is not maintained. 

# Reposity files 
## SW package for use in connection with the on board stm32f446re
 **Known issues**
* System not registering input ADC values correctly, suspect that the hw setup for the ADC's are wrong. look into changing them
* The serial port output does not cycle properly, only shows once.
* There probably is some rough edges that require refinement in regards to the inverter logic.

## KiCad 9.0 files
The kicad files represent the board schematics and the board pcb layouts
* There have been made few changes post production, but none that change functionality.

## 3D files for the 3d printed enclosures and the cooling adapter
Enclosures have been made for 
* LCL filter
  * Seperate box for inductors
* DC link filter w. measurements
  * Seperate enclosure for DC link capacitor
* Inverter
* Inverter cooling TMS interface
  
