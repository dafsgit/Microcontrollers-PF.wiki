# **Resumen**
...

Fue utilizado el software MPLAB X IDE para programar este sistema escrito en lenguaje C. Posteriormente se comprobó el funcionamiento en el software de simulación Proteus para finalmente implementarlo de manera física.


# **Conceptos básicos**
### _Lenguaje de programación C_
Lenguaje de medio nivel que dispone de las estructuras típicas de los lenguajes de alto nivel pero, a su vez, dispone de construcciones del lenguaje que permiten un control a bajo nivel. Con el se desarrollan tanto aplicaciones como sistemas operativos a la vez que forma la base de otros lenguajes más actuales como Java, C++ o C#. 

### _ADC_
El conversor analógico-digital es una parte del microcontrolador que permite convertir un voltaje analógico externo en un número, con el que podemos operar.

### _Interrupciones_
Eventos que hacen que el microcontrolador PIC deje de realizar la tarea actual y pase a efectuar otra actividad.  Las interrupciones permiten que un solo microcontrolador ejecute varias tareas (no exactamente al mismo tiempo) dependiendo del evento que desencadene la interrupción.

# **Materiales**
 1) Protoboard: tablero con orificios conectados eléctricamente entre sí en el interior, sirve para el armado de circuitos debido a que se pueden conectar componentes eléctricos y cables.

 2) PIC18F4550: circuito integrado programable capaz de realizar y controlar tareas programadas. 8 Bits, 48 MHz, 32 KB, 2 KB, 40 pines.

 3) Potenciómetro: Componente resistivo que al manipularlo entrega un distinto nivel a la salida (mayor o menor). Se comporta como un divisor de tensión.

 4) LCD 16x2: Un LCD (Liquid Crystal Display), pantalla de cristal líquido, es una herramientas utilizada para desplegar información sobre una pantalla a través caracteres formados por pixeles. El tipo de LCD 16x2 utilizado permite desplegar 16 caracteres en cada una de las 2 filas que contiene el display.

# **Descripción**
...

### _¿Cómo lo hace?_
Lo primero es configurar la interrupción del ADC: limpiar la Interrupt Flag y encender su Interrupt Enable. También hay que configurar el modo de trabajo del PWM y el pin por donde saldrá, que elegimos como RC1. De todo esto se encarga la siguiente función, que a su vez contiene la inicialización de todos los componentes necesarios. También se mostrará el valor de la conversión del ADC en un LCD 16x2.
```
void SYSTEM_Initialize(void){
    INTERRUPT_Initialize();
    PIN_MANAGER_Initialize();
    OSCILLATOR_Initialize();
    XLCD_Initialize();
    ADC_Initialize();
    PWM2_Initialize();
    TMR2_Initialize();
}
```
Se debe encender el Global Interrupt Enable y hay que hacer lo mismo con el Peripheral Interrupt Enable, pues el Timer 2 y el ADC son considerados como periféricos. La configuración del PWM mencionada anteriormente se encarga de limpiar la Interrupt Flag del timer y encender su Enable individual, así como indicar el nivel de prescaler (1:4) y postscaler (1:1) que se estará utilizando.
```
INTCONbits.GIE = 1;
INTCONbits.PEIE = 1;	
```
Con ayuda de algunas funciones ya hechas para el LCD, se indica en el primer renglón que lo que se imprimirá será el valor de conversión de voltaje del ADC.
```
while(BusyXLCD());
putrsXLCD("**ADC Value**");
```
Se inicializa el valor del duty cycle de la señal en un valor intermedio para iniciar la emisión de voltaje y que el LED funcione. También se configura el valor máximo al que el timer 2 va a contar en el registro `PR2`, esto para definir la frecuencia de la señal PWM. Se inicia la primera conversión del ADC con una función ya definida que recibe el número del canal por el que se manda el valor analógico a convertir; ya que el potenciómetro estará conectado a RA0, el número de canal enviado es 0 porque este canal está multiplexado con este pin.
```
PWM2_LoadDutyValue(100);
PR2 = 49;
ADC_StartConversion(0);
```
El ADC está programado como interrupción; cuando termine una conversión, su Interrupt Flag se pondrá en ALTO y desencadenará la rutina de interrupción.
```
void ADC_ISR(void){
    ADC_Value = ADC_GetConversionResult();
    
    //set user's flag to continue processing in while loop
    ADC_Flag = 1; 
    
}
```
Esta función indica que la variable `ADC_Value` toma como valor el resultado de la conversión e indica por otra bandera al ciclo infinito del main que imprima el valor actualizado del ADC. Esto se realiza limpiando primero la bandera, construyendo un buffer con el valor actual, situando el cursor del LCD en la segunda fila e imprimiendo el buffer con ayuda de las funciones de la librería. Después, se calcula el nuevo valor del duty cycle de la señal PWM con una fórmula y se carga con ayuda de otra función. Al terminar este procedimiento, se inicia una nueva conversión para actualizar continuamente los valores.
```
while (1)
    {
        if(ADC_Flag == 1)
        {
            ADC_Flag = 0;
            sprintf(ADC_Buffer, "%d    ", ADC_Value);
            //
            while(BusyXLCD());
            SetDDRamAddr(0x40);
            //
            while(BusyXLCD());
            putsXLCD((unsigned char *) ADC_Buffer);
            
            duty = (int)(20+(ADC_Value/5.75));
            PWM2_LoadDutyValue(duty);
            
            ADC_StartConversion(0);
        }
        
    }
```

# **Resultados**
El programa se editó en _MPLAB X IDE_ y se programó en lenguaje C. Sin embargo, se utilizó el software de simulación _Proteus 8 Professional_ para visualizarlo y comprobar su correcto funcionamiento antes de armarlo en físico. Esto gracias a que en _Proteus_ se puede simular el LCD, ya que posee las librerías de este componente.

Para armar el circuito completo se utilizó el PIC18F4550, un potenciómetro, un LCD 16x2, un speaker, una resistencia de 330 ohms y la representación de una fuente de voltaje de 5V para simular la señal en ALTO. También se puede añadir un osciloscopio para monitorear el comportamiento y frecuencias de las señales en contacto con el speaker.

El esquemático del circuito se ve así:

![](https://github.com/dafsgit/Microcontrollers-PF/blob/main/images/circuito.png)


El funcionamiento del circuito se puede ver al dar clic [AQUÍ](https://youtu.be/E5y4aohkGJI). En el vídeo se puede ver que el tiempo de la implementación física es 3 veces mayor a la implementación en Proteus (que se puede ver [AQUÍ](https://youtu.be/vETcm64sxcc)), esto es porque la frecuencia de operación en el simulador es mayor a la frecuencia del PIC18F4550 en el que se implementó físicamente. Sin embargo, el objetivo del proyecto se logró de cualquier forma, incrementando la dificultad conforme el tiempo pasaba.

También se puede apreciar cómo cambia la frecuencia de la señal dependiendo de la nota de la canción que esté sonando en ese momento. Se amplificó un poco el audio con ayuda de un cartoncito, ya que el buzzer suena muy bajo. Encontramos que sin ponerle una resistencia en serie, el circuito no funciona. Sin embargo, si le colocamos una resistencia muy grande (10k ohms), el buzzer suena muy poquito. Para que se alcanzara a distinguir el cambio de nota, utilizamos una resistencia de 220 ohms. En el resto del video, se aprecia el curso del juego y el puntaje que el jugador va obteniendo. Al final se muestra el puntaje total que se obtuvo.

# **Conclusiones**
...