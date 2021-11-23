# **Resumen**
En esta última entrega correspondiente al proyecto final integramos todos los conocimientos puestos en práctica durante el curso para implementar un videojuego basado en microcontrolador, el cual podría ser visto a través de un display LCD y manipulado a través de un potenciómetro.

El videojuego que se implementó consistía en un personaje el cual tendría que evitar chocar con los obstáculos que iban avanzando a lo largo del lcd, esto lo lograba a través de un potenciómetro, que partiendo de cierto voltaje proporcionado, se definía si el carácter debía presentarse arriba o abajo, con la finalidad que en el mismo instante de tiempo no se encontrara en la misma posición a un obstáculo. 

Continuando con objetivos de trabajar con tiempos específicos, conforme pasaba el tiempo, el videojuego aumentaba su complejidad barriendo los obstáculos de forma más rápida a la vez que era acompañado por una canción la cual también incrementaba su velocidad con el mismo factor multiplicativo del juego. 

En la esquina del display se mostraba los puntos acumulados obtenidos por avanzar en el juego, conforme la complejidad aumentaba los puntos obtenidos por obstáculo también eran mayores.

Fue utilizado el software MPLAB X IDE para programar este sistema escrito en lenguaje C. Posteriormente se comprobó el funcionamiento en el software de simulación Proteus para finalmente implementarlo de manera física y comprobar su correcto funcionamiento en el laboratorio.


# **Conceptos básicos**
### _Lenguaje de programación C_
Lenguaje de medio nivel que dispone de las estructuras típicas de los lenguajes de alto nivel pero, a su vez, dispone de construcciones del lenguaje que permiten un control a bajo nivel. Con el se desarrollan tanto aplicaciones como sistemas operativos a la vez que forma la base de otros lenguajes más actuales como Java, C++ o C#. 

### _ADC_
El conversor analógico-digital es una parte del microcontrolador que permite convertir un voltaje analógico externo en un número, con el que podemos operar.

### _Interrupciones_
Eventos que hacen que el microcontrolador PIC deje de realizar la tarea actual y pase a efectuar otra actividad.  Las interrupciones permiten que un solo microcontrolador ejecute varias tareas (no exactamente al mismo tiempo) dependiendo del evento que desencadene la interrupción.

### _Transductores electroacústicos_
Es un dispositivo que transforma la energía eléctrica en acústica, o al revés. Estos son conocidos por todos en 2 tipos, micrófonos y altavoces. Un tipo de altavoz es un buzzer (zumbador), el cuál al suministrar determinado voltaje produce un sonido a partir de un zumbido continuo o intermitente de un mismo tono.

### _Timer0_
Es un temporizador/contador ascendente de 8 bits con una amplia gama de aplicaciones en la práctica. Es muy conveniente en programas o subrutinas para generar pulsos de duración arbitraria, en medir tiempo o en contar los pulsos externos (eventos) casi sin limitaciones.

# **Materiales**
 1) Protoboard: tablero con orificios conectados eléctricamente entre sí en el interior, sirve para el armado de circuitos debido a que se pueden conectar componentes eléctricos y cables.

 2) PIC18F4550: circuito integrado programable capaz de realizar y controlar tareas programadas. 8 Bits, 48 MHz, 32 KB, 2 KB, 40 pines.

 3) Potenciómetro: Componente resistivo que al manipularlo entrega un distinto nivel a la salida (mayor o menor). Se comporta como un divisor de tensión.

 4) LCD 16x2: Un LCD (Liquid Crystal Display), pantalla de cristal líquido, es una herramientas utilizada para desplegar información sobre una pantalla a través caracteres formados por pixeles. El tipo de LCD 16x2 utilizado permite desplegar 16 caracteres en cada una de las 2 filas que contiene el display.

 5) Resistencias: componente eléctrico utilizado para reducir la cantidad de corriente que pasa a través de un conductor.

 6) Bocina: dispositivo capaz de transformar la energía eléctrica en energía acústica.

# **Descripción**
El propósito de este proyecto es realizar un juego en una pantalla LCD 16x2, donde se controla un avatar y la música usando timers e interrupciones. Se utilizó un potenciómetro para regular la posición del avatar. Por este motivo, el pin RA0 del PIC18F4550 se asignó como entrada y el pin RD7 como salida, pues por ahí se conectará la bocina o buzzer. Para delimitar los periodos de cada nota se utilizó Timer 0 y para contar los segundos, se utilizó el Timer 2 del microcontrolador. Se utilizó el ADC para convertir el voltaje analógico que entrega el potenciómetro a un número del 0 a 1023, gracias a esta conversión, se puede determinar si el avatar aparece en la fila de arriba o en la de abajo del LCD. El convertidor analógico-digital tiene asociada una interrupción para cuando termina una conversión, por lo que el programa se basó en ello para desencadenar las acciones siguientes.

### _¿Cómo lo hace?_
Lo primero es configurar la interrupción del ADC: limpiar la Interrupt Flag y encender su Interrupt Enable. De todo esto se encarga la siguiente función, que a su vez contiene la inicialización de todos los componentes necesarios.
```
void SYSTEM_Initialize(void){
    INTERRUPT_Initialize();
    PIN_MANAGER_Initialize();
    OSCILLATOR_Initialize();
    XLCD_Initialize();
    ADC_Initialize();
    TMR0_Initialize();
    TMR2_Initialize();
}
```
Se debe encender el Global Interrupt Enable y hay que hacer lo mismo con el Peripheral Interrupt Enable, pues el Timer 2 y el ADC son considerados como periféricos.
```
INTCONbits.GIE = 1;
INTCONbits.PEIE = 1;	
```
La función para inicializar cada timer se encarga de limpiar la Interrupt Flag del timer en cuestión y encender su Enable individual, así como indicar el nivel de prescaler y postscaler que se estará utilizando. Ambos timers cuentan ciclos de instrucciones.

El Timer 0 se ocupa de delimitar la frecuencia de cada nota, por lo que su ISR (rutina de interrupción) no hace más que identificar qué nota está indicada y manda a llamar otra función que asigna valores a dos variables: `f` es el entero que supone la frecuencia de la nota y `init` es el valor inicial con el que el timer debe empezar a contar hasta desbordarse en 65535, ya que el prescaler está desactivado. Después hay una estructura `if` que determina si la nota es un silencio; si no lo es, identifica el valor anterior de la salida, para ponerse al contrario. Acto seguido, se escribe el valor inicial del timer, se enciende el timer y se espera a que se desborde. Si es un silencio, se utilizan los valores iniciales de la letra DO, pero en ningún momento se pone en ALTO la salida, dejando que pase un segundo completo en BAJO. Para relacionar la música con la animación, cada que toca cambiar de nota, se enciende una bandera para desplazar el LCD, que se leerá en el main.
```
void TMR0_ISR(void)
{
    // add your TMR0 interrupt custom code
    T0CONbits.TMR0ON = 0;
    INTCONbits.TMR0IF = 0;
    if(i<ciclos){
        if(f!=0){
            if(PORTDbits.RD7 == 0){
                PORTDbits.RD7 = 1;
            }else if(PORTDbits.RD7 == 1){
                PORTDbits.RD7 = 0;
            }
        }
        else{
            PORTDbits.RD7 = 0;
        }
        TMR0_WriteTimer(init);
        i++;
    }else{
        PORTDbits.RD7 = 0;
        i = 0;
        if(currentNote<sizeNotas){
            parseNote(notas[currentNote]);
            currentNote++;
        }else{
            currentNote = 0;
        }
        // Shift LCD
        LCD_Flag = 1;
    }  
    T0CONbits.TMR0ON = 1;
}
```
Ya que el juego debe volverse más rápido cada 15 segundos, la ISR del Timer 2 se programó para ejecutarse cada cierto tiempo, pero debido a la frecuencia del PIC, tenemos que implementar un preescaler mayor a las opciones que hay para el timer. Lo implementamos contando ciclos para juntar 1 segundo con la variable `j`. Cuando se completan esos ciclos, es 1 segundo, la función pregunta en qué segundo va el juego (que debe durar 90 segundos) y de acuerdo a ello, asigna el valor del factor multiplicativo para los puntos `v` y para la música `vi`, que es inverso. Si se pasa del tiempo que debe durar el juego, se detienen los 2 timers, se deshabilita el interrupt del ADC y se levanta una bandera para indicar que el juego ha terminado, que se leerá en el main. Esta función también suma los puntos dependiendo del factor multiplicativo, pues cada segundo que pasa sube el puntaje del jugador.
```
void TMR2_ISR(void){
    PIR1bits.TMR2IF = 0;
    if (j<ciclos1s){
        j++;
    }else{
        if(segundos < 15){
            v = 1;
            vi = 12;
        }else if(segundos < 30){
            v = 2;
            vi = 10;
        }else if(segundos < 45){
            v = 3;
            vi = 8;
        }else if(segundos < 60){
            v = 4;
            vi = 4;
        }else if(segundos < 75){
            v = 5;
            vi = 2;
        }else if(segundos < 90){
            v = 6;
            vi = 1;
        }else{
            //para el juego
            v = 0;
            TMR0_StopTimer();
            TMR2_StopTimer();
            PIE1bits.ADIE = 0;
            LCD_Flag = 0;
            ADC_Flag = 0;
            GAME_OVER = 1;
        }
        j = 0;
        segundos++;
        points += v;
    }
}
```

Ya en la función `main`, con ayuda de algunas funciones ya hechas para el LCD, se crean los nuevos caracteres para el jugador y una especie de arañita para el enemigo que hay que evitar en el juego. También se definen variables para que sea más fácil llamar estos nuevos caracteres, así como los valores "actuales" de la columna que controla el jugador.
```
    while(BusyXLCD());
    SetCGRamAddr(0x40);
    while(BusyXLCD());
    // Navecita
    WriteDataXLCD(0x10);
    WriteDataXLCD(0x1E);
    WriteDataXLCD(0x18);
    WriteDataXLCD(0x1F);
    WriteDataXLCD(0x18);
    WriteDataXLCD(0x1E);
    WriteDataXLCD(0x10);
    WriteDataXLCD(0x00);
    // Enemigo
    WriteDataXLCD(0x11);
    WriteDataXLCD(0x0A);
    WriteDataXLCD(0x0E);
    WriteDataXLCD(0x1F);
    WriteDataXLCD(0x0E);
    WriteDataXLCD(0x0A);
    WriteDataXLCD(0x11);

    nave = 0x00;
    enemigo = 0x01;
    
    act_row1 = ' ';
    act_row2 = nave;
```
Para colocar enemigos en las filas, se definieron arreglos con locaciones de memoria específicas para la DDRAM del LCD. Con una estructura `for` se llenan esas locaciones con enemigos.
```
unsigned char top_row[6] = {2, 11, 20, 29, 38, 39};
unsigned char bottom_row[4] = {7, 16, 25, 34};

    //the obstacles are shown, top row
    for(unsigned char i=0; i < 6; i++)
    {
        while(BusyXLCD());
        SetDDRamAddr(top_row[i]);
        
        while(BusyXLCD());
        WriteDataXLCD(enemigo);
    }

    //bottom row
    for(unsigned char i=0; i < 4; i++)
    {
        while(BusyXLCD());
        SetDDRamAddr(64+bottom_row[i]);
        
        while(BusyXLCD());
        WriteDataXLCD(enemigo);
    }
```
Para evitar parpadeos extraños en el display, apagamos el cursor y el blink. Lo siguiente es inicializar en `BAJO` la señal de la música y encender ambos timers para que comiencen a contar el tiempo y llevar el ritmo del juego.
```
while(BusyXLCD());
    WriteCmdXLCD(CURSOR_OFF & BLINK_OFF);
    
    PORTDbits.RD7 = 0;
    TMR0_StartTimer();
    TMR2_StartTimer();
```
Se inicia la primera conversión del ADC con una función ya definida que recibe el número del canal por el que se manda el valor analógico a convertir; ya que el potenciómetro para controlar a la nave estará conectado a RA0, el número de canal enviado es 0 porque este canal está multiplexado con este pin.
```
    ADC_StartConversion(0);
```
El ADC está programado como interrupción; cuando termine una conversión, su Interrupt Flag se pondrá en ALTO y desencadenará la rutina de interrupción en el main.
```
void ADC_ISR(void){
    ADC_Value = ADC_GetConversionResult();
    ADC_Flag = 1; 
    
}
```
Esta función indica que la variable `ADC_Value` toma como valor el resultado de la conversión e indica por otra bandera al ciclo infinito del main que considere este valor actualizado. Volviendo al main, en el ciclo infinito hay tres condicionales, la primera es: si la ISR del Timer 0 ya indicó que es momento de desplazar el display, entra a una estructura `if` que lo primero que hace es ejecutar esa instrucción, después asigna a la columna de la memoria que ya no se muestra en el display sus valores anteriores (con ayuda de variables temporales), así como el valor a la locación antes del puntaje que se muestra en la esquina superior derecha. Lo siguiente es incrementar el índice que indica la columna DENTRO del display y guardar los valores de esa columna, pues ahí se va a colocar la columna del jugador. Ya que se tienen esos valores, se evalúa si la nave chocó con algún enemigo, y en caso afirmativo, resta puntos dependiendo del factor multiplicativo.
```
while (1){
        if(LCD_Flag == 1){
            LCD_Flag = 0;
            
            // Shift LCD to the left
            while(BusyXLCD());
            WriteCmdXLCD(0b00011000);
            // Assign what was previously there
            while(BusyXLCD());
            SetDDRamAddr(LCDi);
            while(BusyXLCD());
            WriteDataXLCD(temp_row1);
            while(BusyXLCD());
            SetDDRamAddr(LCDi+0x40);
            while(BusyXLCD());
            WriteDataXLCD(temp_row2);
            if(LCDi < 24){//*************
                while(BusyXLCD());
                SetDDRamAddr(LCDi+13);
                while(BusyXLCD());
                WriteDataXLCD(temp_points);
            }//*************
            // Increment the index
            if(LCDi < 39){
                LCDi++;
            }else{
                LCDi = 0;
            }
            // Keep the characters of the next column
            while(BusyXLCD());
            SetDDRamAddr(LCDi);
            while(BusyXLCD());
            temp_row1 = ReadDataXLCD();
            while(BusyXLCD());
            SetDDRamAddr(LCDi+0x40);
            while(BusyXLCD());
            temp_row2 = ReadDataXLCD();
            if(LCDi < 21){//*************
                while(BusyXLCD());
                SetDDRamAddr(LCDi+16);
                while(BusyXLCD());
                temp_points = ReadDataXLCD();
            }else{
                while(BusyXLCD());
                SetDDRamAddr(0x00);
                while(BusyXLCD());
                temp_points = ReadDataXLCD();
            }//*************
            // Negative points
            if(act_row1 == nave){
                if(temp_row1 == enemigo){
                    points -= v;
                }
            }else{
                act_row1 = temp_row1;
            }
            
            if(act_row2 == nave){
                if(temp_row2 == enemigo){
                    points -= v;
                }
            }else{
                act_row2 = temp_row2;
            }
            
        }
```
El otro condicional del loop infinito en la función main verifica si hay un valor de ADC actualizado, en ese caso entra a una estructura `if` que identifica si es mayor o menor que la mitad del rango. Si es mayor, la nave se coloca en la primera fila del display, si es menor se coloca en la segunda. Aquí también se verifica si chocó con algún enemigo y resta puntos si fue así. Después se coloca el jugador en su nueva posición si esta cambió y coloca el puntaje actual en la esquina superior derecha del display. Luego de todo esto, da la instrucción de realizar una nueva conversión.
```
        if(ADC_Flag == 1){   
            ADC_Flag = 0;
            
            if(ADC_Value>512){
                if(act_row1 != nave){
                    // Negative points
                    if(act_row1 == enemigo){
                        points -= v;
                    }
                    act_row1 = nave;
                    act_row2 = temp_row2;
                }
            }else{
                if(act_row2 != nave){
                    // Negative points
                    if(act_row2 == enemigo){
                        points -= v;
                    }
                    act_row2 = nave;
                    act_row1 = temp_row1;
                }
            }
            
            // Put player in the next column
            while(BusyXLCD());
            SetDDRamAddr(LCDi);
            while(BusyXLCD());
            WriteDataXLCD(act_row1);
            while(BusyXLCD());
            SetDDRamAddr(LCDi+0x40);
            while(BusyXLCD());
            WriteDataXLCD(act_row2);
            
            // Put points in the next column
            if(LCDi < 24){//*************
                while(BusyXLCD());
                SetDDRamAddr(LCDi+13);
            }else{
                while(BusyXLCD());
                SetDDRamAddr(37);
            }
            sprintf(ADC_Buffer, "%03d", points);
            while(BusyXLCD());
            putsXLCD((unsigned char *) ADC_Buffer); //*************
            
            //start new conversion
            ADC_StartConversion(0);
        }
```
La última condición en el main se cumple si la ISR del Timer 2 indica que terminó el juego. En este caso, el LCD imprime el mensaje `"** GAME  OVER **"` en la primera columna, el caracter de la navecita al inicio de la segunda fila, el enemigo al final y en el centro imprime el puntaje alcanzado por el jugador.
```
            if(GAME_OVER == 1){   
            GAME_OVER = 0;
            
            //prints a message
            while(BusyXLCD());
            SetDDRamAddr(LCDi);
            while(BusyXLCD());
            putrsXLCD("** GAME  OVER **");
            
            while(BusyXLCD());
            SetDDRamAddr(LCDi+0x40);
            while(BusyXLCD());
            WriteDataXLCD(nave);
            
            sprintf(ADC_Buffer, "     %04d     ", points);
            while(BusyXLCD());
            putsXLCD((unsigned char *) ADC_Buffer);
            
            while(BusyXLCD());
            WriteDataXLCD(enemigo);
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
Esta última práctica fue una gran manera de cerrar la materia, puso a prueba una gran cantidad de conceptos que se practicaron a lo largo del semestre. Ha sido sin duda la práctica más larga y compleja de todas las hechas.

Al simularse en Proteus el código funciona tal cual se planeó, por otro lado, durante la implementación física sin duda funciona, pero curiosamente el tiempo de duración del juego se triplica; siendo así que se triplican los niveles (las velocidades) de dificultad.

Es un juego sencillo cuya programación y construcción fueron tan entretenidas como el juego mismo.

¡Gracias por todo, profesor!