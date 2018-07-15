Al culminar la interfaz gráfica, se obtuvo un modelo que permitiese al usuario seleccionar la señal a presentar así como la capacidad de trasladarla, ampliarla o reducirla, cambiar el tamaño del eje temporal, mover ele eje, entre otras funciones. A continuación se muestra una imagen de la interfaz.

![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Entrega%20Final/Pic/interfaz%20final.jpeg)

Figura 1: Interfaz gráfica final

La misma tiene muchas funciones de utilidad para el usuario, permitiendo acomodar el gráfico de la señal a conveniencia para su mejor apreciación. Para explicar el funcionamiento de la misma, se recurre a su correspondiente diagrama de bloques, presentado en la Figura 2.

![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Entrega%20Final/Pic/Diagrama%20de%20la%20interfaz%20gráfica%20Processing.png)

Figura 2: Diagrama de Bloques de la Interfaz Gráfica


A continuación se explicará el flujo y función de cada etapa:
Setup(): Encargada de inicializar la pantalla y variables. llama a la función grid() para dar forma a la pantalla, llama la función serialEvent() para iniciar la captura de datos y salta a la función Draw()

grid(): Es la función de dibujar la malla de la pantalla.
serialEvent(): Se encarga de capturar los datos enviados por el Puerto Serial, alojar los mismos en variables para su procesamiento (conversion_analogica, conversion_digital) y luego los almacena en listas para ser graficados posteriormente

draw(): es la función principal o "Main" de processing. De aquí se inicia el ciclo infinito de captura de señal. permite acceder a las funciones update(), paint(). Así mismo, se encarga de verificar los estados de las variables analog1_Flag, analog2_Flag, Dig1_Flag y Dig2_Flag. Con base al estado de los mismos, inicializa el estado de la animación (colores de los botones).

paint(): se encarga de realizar la gráfica en la pantalla. captura los datos enviados por el puerto serial así como el dato de las banderas respectivas de cada señal y, en base a éstas, muestra en pantalla la que esté activa. así mismo entra en la función teclaPresionada() para verificar si el usuario introduce algún comando que altere la gráfica. Del resto de funciones posibles se capta las variaciones de las variables globadas asociadas a cada una.

teclaPresionada(): capta las teclas que el usuario oprima y, dependiendo de la recibida, se ejecuta una función
a = aumenta la amplitud de la escala del eje Y
s = reduce la amplitud de la escala del eje Y
q = aumenta el tamaño de discretización del eje X
w = reduce el tamañno de discretización del eje x
z = traslada hacia abajo la señal graficada
x = traslada hacia arriba la señal graficada
r = desplaza el eje y hacia abajo
t = desplaza el eje y hacia arriba
f = aumenta la amplitud de la señal
g = reduce la amplitud de la señal

