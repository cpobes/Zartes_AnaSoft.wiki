El desarrollo original de los modelos de ruido se basaron en el modelo térmico de 1TB y las ecuaciones de Irwin.
Se creó la función noisesim donde se incorporaba la posibilidad de un 'M' Johnson, pero no del M phonon, por lo que
el tratamiento posterior para visualización, etc es asimétrica (y no generalizable) en ese sentido. Para poder generalizar
adecuadamente estas simulaciones, hay que definir una clase general con un número general de bloques y componentes, cada 
una con posibilidad de un 'M'.