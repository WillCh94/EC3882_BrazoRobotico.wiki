Para esta parte del proyecto, se procedió a medir las entradas pertinentes a las alimentaciones de los canales digitales (Figura 3 y Figura 4) y analógicos correspondientes (Figura 1 y Figura 2). A su vez, dicha medición se realizó considerando, tanto conectado como no conectado, un Diodo Zener en paralelo con la salida de ambos canales.
Los efectos para cada canal se presentan a continuación:

## Alimentación de los Canales Analógicos


![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/medición%20canales%20de%20alimentación/salida%20canal%20analógico%20sin%20zener%20vs%20entrada.jpeg)

Figura 1: Salida Sin Zener VS Entrada para el Canal Analógico


![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/medición%20canales%20de%20alimentación/salida%20canal%20analogico%20con%20zener%20vs%20entrada.jpeg)

Figura 2: Salida con Zener VS Entrada para el Canal Analógico


como se puede apreciar, para la entrada sin Zener, la señal a la salida del sistema es igual a la introducida a la entrada, una señal sinusoidal. Por otra parte, con la inclusión del diodo Zener, se aprecia una ligera deformación en el semi-ciclo positivo, producto de la saturación generada por el mismo.
Al momento de incorporar los sensores analógicos, se debe tener en cuenta dicha diferencia. No obstante, al optar por usar un acelerómetro, ésta no será tan significativa pues lo importante es poder captar diferencias de tensión notorias al momento de medir los cambios de posición.


## Alimentación de los Canales Digitales


![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/medición%20canales%20de%20alimentación/salida%20canal%20digital%20sin%20zener%20vs%20entrada.jpeg)

Figura 3: Salida sin Zener VS Entrada para el Canal Digital


![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/medición%20canales%20de%20alimentación/salida%20canal%20digital%20con%20zener%20vs%20entrada.jpeg)

Figura 4: Salida con Zener VS Entrada para el Canal Digital


Al igual que en el caso pasado, mientras que la salida sin Zener suele ser la esperada, considerando que para este caso es menor que la entrada introducida debido al divisor de tensión del circuito, la salida con él presenta una menor magnitud positiva. Para el caso de la señal digital, se manifiesta en pulsos menos elevados, es decir, de menor magnitud.
Para el caso de los sensores digitales a implementar, es importante asegurar que la tensión de salida pasa el umbral de medida requerido para que se pueda registrar la medida correctamente. De resto, siempre que no sobrepase el valor máximo admisible por el microcontrolador, la magnitud de los pulsos no es relevante.