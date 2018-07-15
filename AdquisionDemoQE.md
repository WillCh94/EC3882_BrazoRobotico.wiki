# Aquisición y Procesamiento de Datos

Se procedió a plantear un modelo que permitiera la comunicación entre el DemoQE MC9S08QE128, micro-procesador de freescale, y la computadora.
inicialmente se planteó realizar la prueba de comunicación haciendo uso del potenciómetro, puerto PTA1, pero después se cambió el puerto al PTF0 y se procedió a introducir una señal Sinusoidal a la entrada del mismo. La asignación de pines se aprecia en la figura A.
Para lograr esto, primordialmente se estableció un protocolo de comunicación para el envío de los datos en ambos sentidos. 
el mismo consiste de lo siguiente:


![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Pic/Asignacion%20de%20Pines.jpg)

Figura A: Asignación de Pines del DemoQE


## Protocolo de Comunicaciones
El Protocolo Planteado consiste de la siguiente extructura
* El encabezado: constituido por un Byte que tiene la forma F#, donde F es una constante y # hace referencia al número de tramas enviadas en cada bloque
* Las tramas: Como se desea enviar los datos completos capturados por cada sensor y enviados a su canal correspondiente, tanto el canal digital, que tan solo requiere 1 bit, como el analógico, que contempla 12 bits por condiciones de diseño, se definen las tramas completas como pares de bytes. de esta forma, se puede enviar un conjunto de señales completas en cada trama.
en la siguiente figura se muestra una especificación del Protocolo General. como se aprecia en la misma, el máximo de tramas posibles a enviar fundamentada en ese encabezado es de 15, destacando que el cero cuenta como no enviar ninguna trama.


![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Pic/ProtocoloComunicacion.png)

Figura B: Protocolo de comunicación a Implementar

## Comunicación entre DemoQE y PC vía puerto serial
Para esta fase, se procedió a enviar un mensaje desde el DemoQE a la pc. Dicho mensaje consistía en una señal sinusoidal proveniente del generador de funciones que, a través del puerto F0, cuyo correspondiente pin de salida es el 18 (ver Figura A). el pin 3 se usó para tierra. Para fines prácticos, el protocolo de comunicación implementado en esta etapa consistía de un cabecero F2, el cual señalaba que solo se enviarían estrictamente 2 tramas durante toda la experiencia. En la figura C se encuentra el formado del protocolo reducido usado.

![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Pic/ProtocoloParaComunDemoQEPC.png)

Figura C: Protocolo utilizado para la prueba de comunicación entre DemoQE y PC

En esta oportunidad se decidió trabajar con Processing y LabVIEW simultáneamente con la finalidad de probar cual software proporciona las mayores facilidades para el desarrollo del proyecto.

## Resultados
Durante el desarrollo de los eventos, finalmente se logró realizar con Processing. los resultados fueron completamente satisfactorios (ver Figura D, E, F, G y H)

![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Primera%20Comunicación%20Serial/Processing/señal%20sinusoidal%20a%2010khz.png)

Figura D: Señal Sinusoidal a 10kHz


![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Primera%20Comunicación%20Serial/Processing/señal%20sinusoidal%20a%201khz.png)

Figura E: Señal Sinusoidal a 1kHz

![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Primera%20Comunicación%20Serial/Processing/señal%20sinusoidal%20a%20100hz.png)

Figura F: Señal Sinusoidal a 100Hz


![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Primera%20Comunicación%20Serial/Processing/cuadrada.png)
Figura G: Señal Cuadrada


![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Primera%20Comunicación%20Serial/Processing/triangular.png)
Figura H: Señal Triangular

## Configuración del DemoQE

Para la configuracion del DEMOQE128 se utilizó Processor Expert, el cual es un sistema de desarrollo para crear y configurar, componentes que funcionan con los microprocesadores o tarjetas freeScale. Esta herramienta está disponible en el IDE de CodeWarrior.

**Componentes del Processor Expert**

Configuracion del CPU
El ProccesorExpert permite realizar configuraciones basicas sobre el CPU

* CPU type: MC9S08QE128CLK
* Clock Settings: Interrupts Enabled
* High speed clock: Internal Clock 32.768 kHz
* Internal bus clock: 16.777216 MHz
* AD1 Convertidor ADC


Los convertidores ADC fueron utilizados en el proyecto para obtener los valores de las señales analógicas, la configuración utilizada fue la siguiente:

* A/D converter: ADC
* Sharing: Deshabilitado
* Interrupt service/event: Habilitado
* A/D Channels: 2
* Channel0: PTA0
* Channel1: PTA1
* A/D resolution: autoselect
* Conversion time: 11.5 uS
* AS1 Serial Asincrono


**PWM1: Pulse Width Modulation**

* PWM or PPG device: TPM32
* Output pin: PTC2
* Interrupt service/event: Deshabilitado
* Periodo: 15 mseg
* Starting pulse width: 0ms

**PWM2: **

* PWM or PPG device: TPM32
* Output pin: PTC3
* Interrupt service/event: Deshabilitado
* Periodo: 15 mseg
* Starting pulse width: 0ms

**PWM3: **

* PWM or PPG device: TPM32
* Output pin: PTC4
* Interrupt service/event: Deshabilitado
* Periodo: 15 mseg
* Starting pulse width: 0ms

**PWM4:**

* PWM or PPG device: TPM32
* Output pin: PTC5
* Interrupt service/event: Deshabilitado
* Periodo: 15 mseg
* Starting pulse width: 0ms

**PWM5: **

* PWM or PPG device: TPMCH3
* Output pin: PTA0
* Interrupt service/event: Deshabilitado
* Periodo: 15 mseg
* Starting pulse width: 0ms

**PWM6: **

* PWM or PPG device: TPMCH3
* Output pin: PTB5
* Interrupt service/event: Deshabilitado
* Periodo: 15 mseg
* Starting pulse width: 0ms

**BitIO: Bit0**

* Pin for IO: PTC0_TPM3CH0
* Direction: Input

**BitIO: Bit1**

* Pin for IO: PTC1_TPM3CH1
* Direction: Input

**BitIO: Bit2**

* Pin for IO: PTA2
* Direction: Input