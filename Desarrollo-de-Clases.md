# Descripción del proceso de rediseño de softare con clases

Estamos rediseñando toda la estructura de software basada en clases. 
Comencé con una clase básica BasicAnalisisClass y BasicTESGeometryClass. 
- _BasicAnalisisClass_: Carga una estructura vieja de datos en una clase. He ido añadiendo métodos para reajustar Zs y ruidos y pintar de forma más cómoda
datos y models.

He creado también un par de clases para gestionar los ruidos: NoiseDataClass y NoiseThermalModelClass. He generalizado bien la construcción del modelo
térmico, pero en realidad la clase ThermalModel podría servir también para las Z(w). La DataClass permite pintar y ajustar los ruidos. Estas clases usaban
originalmente la definición vieja de operating point, que es totalmente cumbersome.

Defino una secuencia de clases para gestionar los puntos de operación: 
- _BasicOperatingPoint > GeneralDynamicOperatingPointClass > ModelDependentOperatingPointClass_: Estas clases sí usan herencia de forma que los parámetros básicos no hace falta redefinirlos en cada clase, sólo se añade lo nuevo. Sigue faltando 
convertir en clase el SETUP, tanto el TES como el circuito. 