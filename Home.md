# Objetivos del proyecto
1. Realizar la grabación de voz de cada uno de los integrantes para una vocal en el idioma español.
2. Mediante un espectrograma de la grabación de la vocal determinar la localización del primer y segundo formante de la correspondiente vocal.
3. Diseñar dos filtros pasa-banda (uno tipo FIR y otro IIR), para cada uno de los formantes. Investigar el ancho de banda requerido para separar de las demás vocales. 
4. Realizar la simulación de funcionamiento en MATLAB.
5. Implementar los filtros en la DSP.

# Análisis en MATLAB
## Análisis de la respuesta en frecuencia de la grabación de la señal
Se grabó la señal en un solo canal, con una frecuencia de muestreo de 8 kHz, debido a limitaciones del DSP y 16 bits de resolución. Se grabó durante cinco segundos una persona enunciando la letra *a* y luego la misma persona enunciando las cinco vocales en español. Esta señal se exportó y se observó el comportamiento a continuación.

![Audio time](https://i.imgur.com/s2iUNTV.png)

![FFT filter1](https://i.imgur.com/nsU2eLa.png)

![Audio frequency](https://i.imgur.com/WREttUS.png)

![FFT filter2](https://i.imgur.com/rL2XQbX.png)

Siendo esta la grabación de las cinco vocales y habiendo previamente identificado las formantes correspondientes a la letra *a*, se simularon los filtros.


## Diseño de filtros
### Filtro FIR
Se implementó un filtro FIR de ventana rectangular con frecuencia central de 1364 Hz, donde según nuestro análisis se encontraba el segundo formante. Se escogió un criterio prudente dejar 100 Hz por cota del filtro pasabanda, razón por la cual se escoge f1 como 1264 Hz y f2 como 1464 Hz. Conociendo las limitaciones del DSP en su acceso directo a memoria, se diseñó el filtro para una frecuencia de muestreo de 8 kHz y se realizó un FIR de orden 8. Para la estructura se usa la forma directa.

![Bode filtro FIR](https://i.imgur.com/foNp8CB.jpg)

### Filtro IIR
Debido a las limitaciones del DSP en su acceso directo a memoria, se prefirió diseñar un filtro IIR de una sola sección de segundo orden. Se diseñó un filtro Butterworth con frecuencia de muestreo de 8 kHz utilizando la implementación de forma directa II. Utilizando los criterios del filtro FIR, siendo la frecuencia central del primer formante 820 Hz, se escogió f1 como 820 Hy y f2 como 920 Hz.

![Bode filtro IIR](https://i.imgur.com/ne1IczD.jpg)

# Implementación en el DSP
Debido a limitaciones de tiempo de procesamiento en el acceso directo a memoria, se redujo la frecuencia de muestreo de 44100 Hz a 8000 Hz. Esto permitió la implementación de los filtros.
## Resultados

![Filtro FIR | Frecuencias bajas](https://i.imgur.com/s7pf7D3.jpg)

![Filtro FIR | Banda de paso](https://i.imgur.com/hTyrifQ.jpg)

![Filtro FIR | Frecuencias altas](https://i.imgur.com/ddXwetn.jpg)

Las respuestas ilustran directamente lo predicho por el bode. En la banda de rechazo de frecuencias bajas, se observa que efectivamente no hay una atenuación considerable, dado que es una atenuación menor a 10 dB. Por otro lado, a pesar de que f2 esté ubicado en 1464 Hz, es mucho más adelante donde se encuentra una atenuación de más de la mitad de la señal, como predice el Bode del filtro.

![Filtro IIR | Frecuencias bajas](https://i.imgur.com/wydfwYL.jpg)

![Filtro IIR | Banda de paso](https://i.imgur.com/GbgbgVd.jpg)

![Filtro IIR | Frecuencias altas](https://i.imgur.com/hTyrifQ.jpg)

Es con este resultado que se evidencia la ventaja de implementar un filtro IIR. A pesar de que el orden es menor, la implementación representa resultados donde la banda de rechazo está más atenuada tanto en frecuencias bajas como frecuencias altas y con una caída de pendiente mayor que en el caso del filtro FIR.

Se midieron las frecuencias de corte y se encontró que para ambos casos eran lo mismo que dictaba la teoría.

### Evaluación empírica de los filtros
Se usó un par de parlantes y el audio capturado para pasarlo por los filtros implementados en el DSP. Se comprobó la escucha de la letra *a*, para el caso de nuestro grupo, implementando tanto el filtro FIR como el filtro IIR. Por otro lado se usó la grabación de las cinco vocales para comprobar que los filtros efectivamente atenuaban el audio escuchado en las vocales diferentes de la *a*. Naturalmente, el filtro IIR resultó más apreciable que el FIR.

# Otras implementaciones del filtro
En proyectos anteriores, se configuró el GPIO para leer los pulsadores de la tarjeta y se codificaron los switch 5 y 6 para cambiar el filtro que afecta la señal. Se montaron filtros de media, mediana y un filtro pasa altas que simplemente removía el valor promedio de la señal. Esas funciones también están implementadas en el código. También, según se cambie la variable *modo* se puede intercambiar entre la señal multiplicada por constantes o por los filtros. Basta con llamar la función que implementa los filtros para realizar los diferentes tipos de filtro.