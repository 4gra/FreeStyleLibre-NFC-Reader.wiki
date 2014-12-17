# Cosas que hemos encontrado hasta el momento
General: 
* Format seems to be Little Endian Binary
* La etiqueta sólo puede ser leída por el dispositivo lector que inicializó la etiqueta. Sin embargo, esto podría estar relacionado con un problema legal (evitar errores de identificación del paciente), más que una cuestión técnica.

Layout:
* Bytes 317 y 316 contienen el número de minutos desde que se inició el sensor (short value). Este valor se detendrá cuando el sensor llega al final de su vida útil.
* Los datos se separa en dos partes: la primera parte contiene los datos de los últimos 15 minutos (probablemente para el cálculo de la tendencia del nivel de glucosa). La segunda parte contiene datos históricos de las últimas 8 horas.
* Byte 26 contiene el número del bloque que se escribirá en la próxima lectura de la primera parte (tendencia 15 minutos) 
* Byte 27 contiene el número del bloque que se escribirá en la próxima lectura de la segunda parte (datos históricos)
* 15 minutos de datos se encuentra entre los bytes 28-123
* Los datos de tendencia histórica se encuentran entre los bytes 124-315
* Cada muestra de datos tiene un tamaño de 6 bytes
* Los datos de tendencia se escriben como un búfer de tamaño fijo. El siguiente bloque a ser escrito se puede encontrar en el byte 26 y 27 para el bloque 1 / bloque 2
* Después del byte 317 al final hay memoria sin utilizar en la etiqueta (por eso el lector de Abbott es más rápido leyendo que la app. La app se puede optimizar para leer solo los bloques necesarios, entonces es practicamente instantanea la lectura). Cada etiqueta contiene la misma memoria aquí ...

# Información sin confirmar
* Podría ser que cada muestra contenga datos de dos valores con cada uno de 24 bits. Supongo que estos son los datos en bruto del calculo del sensor, que se necesitan para adaptarse a los niveles de glucosa en sangre.

# Cosas a averiguar
* ¿Cómo es la lectura de glucosa en sangre calcula a partir de cada muestra de datos?
* ¿Cómo se puede iniciar el sensor?
* ¿Cómo leer el número de serie de los datos?