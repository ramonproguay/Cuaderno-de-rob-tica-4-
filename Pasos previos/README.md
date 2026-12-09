# Cuaderno de Robótica · 4.º ESO


## Reto 1: Dos LED alternativos

### Diagrama de flujo
<img width="281" height="800" alt="image" src="https://github.com/user-attachments/assets/a2b0f710-3f66-42dc-b32e-87681dcc13b6" />




### ¿Qué queremos conseguir?
Conseguir que dos LED se enciendan uno después del otro. Cuando uno está encendido, el otro está apagado, y cada segundo cambian.

### Materiales
- Arduino
- Protoboard
- 2 LED
- 2 resistencias
- Cables
- Cable USB

### ¿Para qué sirve cada componente?
- **Arduino:** es la placa que hace funcionar el programa y controla los componentes.
- **Protoboard:** sirve para colocar los componentes sin tener que soldarlos.
- **LED:** es una pequeña luz que se enciende cuando le llega corriente.
- **Resistencia:** hace que no pase demasiada corriente y protege el LED.
- **Cables:** conectan los componentes.
- **USB:** permite cargar el programa y alimentar la placa.

### Circuito
<p align="center">
<img src="Imágenes/xjdsfhudxzgghsaghczuhjzscgcyjs.PNG" width="400" alt="Circuito del reto 1"/>
</p>

### Código
<p align="center">
<img src="Imágenes/Codigo_Reto1.svg" width="500" alt="Código del reto 1"/>
</p>

### ¿Cómo funciona el código?
1. En `setup()` se ponen los pines 2 y 3 como salidas, para poder controlar los LED.
2. En `loop()`, se enciende el LED del pin 2 y se apaga el del pin 3.
3. Espera 1 segundo.
4. Después hace lo contrario: apaga el LED del pin 2 y enciende el del pin 3.
5. El ciclo se repite continuamente.

### Algunas palabras del código
- `OUTPUT`: significa que Arduino va a mandar una señal por ese pin, por ejemplo para encender un LED.
- `HIGH`: pone el pin en estado encendido.
- `LOW`: pone el pin en estado apagado.
- `pinMode()`: sirve para decirle a Arduino cómo se va a usar un pin.
- `digitalWrite()`: sirve para encender o apagar algo conectado a un pin.
- `delay(1000)`: hace que Arduino espere 1 segundo antes de seguir.

### Vídeo de ejemplo
<p align="center"><a href="https://www.youtube.com/watch?v=2f6OHwZokGQ"><img src="https://img.youtube.com/vi/2f6OHwZokGQ/hqdefault.jpg" width="400" alt="Vídeo Reto 1 de Lorenzo Robótica"/></a></p>
<p align="center"><a href="https://www.youtube.com/watch?v=2f6OHwZokGQ">▶ Ver vídeo en YouTube</a></p>

---

## Reto 2: LED y pulsador

### Diagrama de flujo

<img width="703" height="740" alt="image" src="https://github.com/user-attachments/assets/af28ac88-2f53-41fd-a638-da9929c69f99" />


### ¿Qué queremos conseguir?
En este reto usamos un botón para controlar un LED. Al pulsar el botón, el LED se apaga; cuando no lo pulsamos, se enciende.

### Circuito
<p align="center">
<img src="Imágenes/Captura.PNG" width="450" alt="Código o montaje del reto 2"/>
</p>

<p align="center">
<img src="Imágenes/captura 2.png" width="700" alt="Montaje del reto 2"/>
</p>

### ¿Cómo funciona?
1. El LED está conectado al pin 13 y el botón al pin 2.
2. Arduino prepara el LED como salida y el botón como entrada.
3. El programa está mirando todo el rato si estamos pulsando el botón.
4. Si está pulsado, apaga el LED.
5. Si no está pulsado, enciende el LED.


---

## Reto 3: Potenciómetro y Monitor Serie

### Diagrama de flujo

<img width="840" height="682" alt="image" src="https://github.com/user-attachments/assets/6eaa5714-4679-49b3-820f-04ba93dca172" />





### ¿Qué queremos conseguir?
Leer el potenciómetro y ver su valor en el ordenador. Si lo giramos, el número que aparece cambia.

### ¿Cómo funciona?
- `analogRead(A2)` sirve para leer el valor que llega por el pin A2.
- Arduino puede leer valores desde **0 hasta 1023**.
- `Serial.begin(9600)` conecta la comunicación entre Arduino y el ordenador.
- `Serial.println()` escribe el número en el Monitor Serie.
- `delay(500)` hace que espere medio segundo antes de repetir.

### Código explicado
- **P2 = A2:** guarda qué entrada analógica vamos a usar.
- **entrada:** variable donde se guarda el valor leído.
- **DutyCycle:** variable que puede guardar el valor convertido para controlar una salida PWM.
- **map():** cambia un número de un intervalo a otro, por ejemplo de 0–1023 a 0–255.

<p align="center">
<img src="Imágenes/tfgyhyt6rygt6rfgytrfgytgtg.PNG" width="250" alt="Código del reto 3"/>
</p>

### Vídeo de ejemplo
<p align="center"><a href="https://www.youtube.com/watch?v=u_LzLcUyPQk"><img src="https://img.youtube.com/vi/u_LzLcUyPQk/hqdefault.jpg" width="400" alt="Vídeo Reto 3 de Lorenzo Robótica"/></a></p>
<p align="center"><a href="https://www.youtube.com/watch?v=u_LzLcUyPQk">▶ Ver vídeo en YouTube</a></p>

---

## Reto 4: Lectura del potenciómetro

### Diagrama de flujo

<img width="850" height="923" alt="image" src="https://github.com/user-attachments/assets/8e836b44-c55a-4ddf-9c5d-540d533ee724" />





### ¿Qué queremos conseguir?
En este reto leemos un potenciómetro conectado a A0 y vemos el número en el Monitor Serie.

### Explicación del programa
- **P1 = A0:** indica que vamos a leer el pin A0.
- **valor:** es la variable donde se guarda el número que lee Arduino.
- **Serial.begin(9600):** inicia la comunicación con el ordenador.
- **analogRead(P1):** lee el potenciómetro y da un número entre 0 y 1023.
- **Serial.println(valor):** enseña el número en pantalla y lo escribe en otra línea.
- **delay(500):** espera medio segundo antes de volver a leer.

<p align="center">
<img src="Imágenes/POTENCIOMETRO.PNG" width="250" alt="Código del reto 4"/>
</p>

### Vídeo de ejemplo
<p align="center"><a href="https://www.youtube.com/watch?v=FqHJXZcOIXY"><img src="https://img.youtube.com/vi/FqHJXZcOIXY/hqdefault.jpg" width="400" alt="Vídeo Reto 4 de Lorenzo Robótica"/></a></p>
<p align="center"><a href="https://www.youtube.com/watch?v=FqHJXZcOIXY">▶ Ver vídeo en YouTube</a></p>

---

## Reto 5: PWM y brillo de un LED

### Diagrama de flujo

<img width="880" height="1107" alt="image" src="https://github.com/user-attachments/assets/f2b1d4a1-1740-4ba9-a270-aade179b8307" />




### ¿Qué queremos conseguir?
En este reto podemos cambiar el brillo de un LED girando un potenciómetro. Arduino lee cuánto lo giramos y usa ese valor para poner el LED más o menos brillante.

### ¿Qué significa PWM?
PWM es una manera de hacer que un LED brille más o menos. Arduino lo enciende y lo apaga muy rápido, y así parece que cambia su brillo.

### Explicación del código
<p align="center">
<img src="Imágenes/captura1.PNG" width="250" alt="Código del reto 5"/>
</p>

1. **Variables**
   - `LED9 = 9`: el LED está conectado al pin 9.
   - `P1 = A0`: el potenciómetro se lee desde A0.
   - `valor`: guarda la lectura del potenciómetro.
   - `DutyCycle`: guarda el valor que controla el brillo.

2. **En `setup()`**
   - `pinMode(LED9, OUTPUT)` prepara el pin 9 como salida.
   - `Serial.begin(9600)` permite mostrar datos en el ordenador.

3. **En `loop()`**
   - `analogRead(P1)` lee el potenciómetro (0–1023).
   - `map(valor, 0, 1023, 0, 255)` convierte la lectura a 0–255.
   - `Serial.println(DutyCycle)` muestra el resultado.
   - `analogWrite(LED9, DutyCycle)` cambia el brillo del LED.
   - `delay(100)` espera 100 milisegundos.

**Importante:** para usar PWM en Arduino UNO, el pin debe ser compatible con PWM. El pin 9 sí lo es.

### Vídeo de ejemplo
<p align="center"><a href="https://www.youtube.com/watch?v=ZORLppsyEgE"><img src="https://img.youtube.com/vi/ZORLppsyEgE/hqdefault.jpg" width="400" alt="Vídeo Reto 5 de Lorenzo Robótica"/></a></p>
<p align="center"><a href="https://www.youtube.com/watch?v=ZORLppsyEgE">▶ Ver vídeo en YouTube</a></p>

---

## Reto 6: Sensor ultrasónico

### Diagrama de flujo

<img width="931" height="1151" alt="image" src="https://github.com/user-attachments/assets/2458696a-6eec-444d-a848-2299adf78459" />




### ¿Qué queremos conseguir?
Medir la distancia a un objeto. En esta práctica, si el objeto está a menos de 15 cm, se activa un LED o aparece un aviso.

### ¿Cómo funciona el sensor?
- **TRIG:** envía una señal ultrasónica.
- **ECHO:** recibe la señal cuando rebota en un objeto.
- Arduino calcula el tiempo que tarda en volver y lo usa para medir la distancia.

### Explicación del programa
- `#include "Ultrasonic.h"`: añade la librería que permite usar el sensor.
- `TRIG_PIN 12` y `ECHO_PIN 11`: indican los pines conectados al sensor.
- `Ultrasonic OurModule(TRIG_PIN, ECHO_PIN)`: crea el objeto que controla el sensor.
- `Serial.begin(9600)`: inicia la comunicación con el ordenador.
- `Serial.println()`: muestra un mensaje en el Monitor Serie.
- `pinMode()`: configura el pin del LED.
- `Serial.print()`: muestra la distancia medida.
- `delay(100)`: espera 100 milisegundos antes de repetir la medición.

<p align="center">
<img src="Imágenes/Captura (1).PNG" width="350" alt="Código del reto 6"/>
</p>

### Vídeo de ejemplo
<p align="center"><a href="https://www.youtube.com/watch?v=EXzA4VjIh4Y"><img src="https://img.youtube.com/vi/EXzA4VjIh4Y/hqdefault.jpg" width="400" alt="Vídeo Reto 6 de Lorenzo Robótica"/></a></p>
<p align="center"><a href="https://www.youtube.com/watch?v=EXzA4VjIh4Y">▶ Ver vídeo en YouTube</a></p>

### Reto 6.1: Reto no dirigido 2

**Objetivo:** conseguir que el LED cambie su brillo según la distancia a la que está un objeto. Cuanto más cerca esté, más luminosidad tendrá el LED.

**Diagrama de flujo**
<p align="center">
<img src="Imágenes/diagrama 6.1.png" width="400" alt="Diagrama de flujo del reto 6.1"/>
</p>

**¿Cómo funciona el código?**
1. Se incluye la librería `Ultrasonic.h`, que permite utilizar el sensor.
2. Se declaran los pines TRIG (4), ECHO (5) y LED (9).
3. En `setup()`, se inicia el Monitor Serie a 9600 y el pin del LED se configura como salida.
4. En `loop()`, el sensor mide la distancia en centímetros.
5. `map()` transforma la distancia en un valor de brillo.
6. `analogWrite()` aplica ese brillo al LED. El valor PWM va de 0 (apagado) a 255 (máximo brillo).
7. El programa espera 100 ms y vuelve a medir.

**Partes importantes**
- `torticulis.read(CM)`: obtiene la distancia en centímetros.
- `map(valor, 0, 1023, 0, 40)`: convierte un valor a otro intervalo. En este código se usa el potenciómetro para establecer el límite.
- `analogWrite(LED, mapa)`: regula el brillo del LED.

### Reto 6.2: Reto no dirigido 3

**Objetivo:** añadir un potenciómetro para elegir la distancia a la que se activa el LED de emergencia. Al girarlo, se cambia el límite de proximidad.

**Diagrama de flujo**
<p align="center">
<img src="Imágenes/diagrama 6.2.png" width="400" alt="Diagrama de flujo del reto 6.2"/>
</p>

**¿Cómo funciona el código?**
1. Se declaran los pines del sensor (TRIG 4 y ECHO 5), el LED (9) y el potenciómetro (A0).
2. En `setup()`, se inicia la comunicación serie y se configura el LED como salida.
3. `analogRead(A0)` lee el potenciómetro, con valores de 0 a 1023.
4. `map(valpot, 0, 1023, 0, 40)` convierte esa lectura en una distancia límite de 0 a 40 cm.
5. El sensor ultrasónico mide la distancia real al objeto.
6. Si la distancia es menor que el límite, el LED se enciende y aparece un aviso. Si no, se apaga.
7. Se espera 100 ms y se repite el proceso.

**Partes importantes**
- `valpot`: guarda la lectura del potenciómetro.
- `mapa`: guarda la distancia límite elegida.
- `lecturasoniditos`: guarda la distancia medida.
- `if (lecturasoniditos < mapa)`: comprueba si el objeto está dentro del límite.
- `digitalWrite(LED, HIGH/LOW)`: enciende o apaga el LED.

**Detalle a revisar:** en la captura aparece `map(valpot, 0, 1023, 0, 40)`, por lo que el potenciómetro selecciona un límite entre 0 y 40 cm. La comparación debe usar ese límite para activar el aviso.

##  7 Servomotor

<img width="583" height="355" alt="image" src="https://github.com/user-attachments/assets/e166ff16-9500-4e76-a29c-564d602a9cbe" />

<img width="465" height="291" alt="image" src="https://github.com/user-attachments/assets/7e8b6cec-b261-4b1b-8fd2-b563bec37d9b" />

**¿Cómo funciona el código?**

1. `#include <Servo.h>` añade la librería necesaria para controlar el servomotor.
2. `Servo Servea;` crea el servomotor y le da el nombre `Servea`.
3. En `setup()`, `Servea.attach(3)` indica que la señal del servomotor está conectada al pin 3 de Arduino.
4. En `loop()`, `Servea.write(180)` hace que el servomotor gire hasta los 180 grados.
5. `delay(1000)` espera un segundo.
6. Después, `Servea.write(0)` devuelve el servomotor a la posición de 0 grados.
7. Otro `delay(1000)` espera un segundo antes de repetir el proceso.



https://github.com/user-attachments/assets/f7be35c1-69cc-44e9-9503-cf7f408d5496

## Servomotor no dirigido 4


```cpp
#include <Servo.h>

Servo miServo;

void setup() {
  miServo.attach(3);
}

void loop() {

  // Girar de 0 a 180 grados
  for (int angulo = 0; angulo <= 180; angulo++) {
    miServo.write(angulo);
    delay(15);
  }

  // Volver de 180 a 0 grados
  for (int angulo = 180; angulo >= 0; angulo--) {
    miServo.write(angulo);
    delay(15);
  }
}
```



**¿Cómo funciona el código?**

1. `#include <Servo.h>` añade la librería para controlar el servomotor.
2. `Servo miServo;` crea el servomotor y le da el nombre `miServo`.
3. En `setup()`, `miServo.attach(3)` indica que el servomotor está conectado al pin digital 3.
4. El primer bucle `for` empieza con el ángulo en 0 y lo aumenta de uno en uno hasta llegar a 180 grados.
5. Dentro del bucle, `miServo.write(angulo)` mueve el servomotor al ángulo indicado y `delay(15)` espera 15 milisegundos.
6. El segundo bucle `for` empieza en 180 grados y va disminuyendo el ángulo de uno en uno hasta llegar a 0.
7. Al terminar, el programa vuelve a empezar y repite el movimiento.

https://github.com/user-attachments/assets/1c3521ca-c635-4c68-82fd-26eb452fe790






## Servomotor no dirigido 5

<img width="465" height="354" alt="image" src="https://github.com/user-attachments/assets/55457ce7-073d-48d8-aaf8-5f3080c2633d" />

**¿Cómo funciona el código?**

1. `#include <Servo.h>` añade la librería que permite controlar el servomotor desde Arduino.
2. `Servo miServo;` crea el servomotor y le pone el nombre `miServo`.
3. `int potenciometro = A0;` indica que el potenciómetro está conectado a la entrada analógica A0.
4. Se crean las variables `valorPotenciometro` y `angulo` para guardar la lectura del potenciómetro y el ángulo del servomotor.
5. En `setup()`, `miServo.attach(5)` conecta el control del servomotor al pin 5.
6. En `loop()`, `analogRead(potenciometro)` lee el valor del potenciómetro, que puede ir de 0 a 1023.
7. `map(valorPotenciometro, 0, 1023, 0, 180)` transforma ese valor en un ángulo entre 0 y 180 grados.
8. `miServo.write(angulo)` mueve el servomotor hasta el ángulo calculado.
9. `delay(15)` espera 15 milisegundos antes de repetir el proceso.


https://github.com/user-attachments/assets/4a79091a-6840-480a-885b-855db9f5af3b



## Servomotor no dirigido 6



https://github.com/user-attachments/assets/bf71dd28-1fd5-4d2c-9152-d67800094b20

<img width="320" height="485" alt="image" src="https://github.com/user-attachments/assets/5508aa47-987e-4cca-98c4-726259c5ab9e" />

**¿Cómo funciona el código?**

1. `#include <Servo.h>` añade la librería para controlar el servomotor.
2. `#include "Ultrasonic.h"` añade la librería que permite utilizar el sensor ultrasónico.
3. `TRIG 12` y `ECHO 11` indican los pines que utiliza el sensor para enviar y recibir la señal.
4. `Ultrasonic OurModule(TRIG, ECHO)` crea el sensor ultrasónico con esos dos pines.
5. En `setup()`, `Servo.attach(3)` conecta el servomotor al pin 3 y `Serial.begin(9000)` inicia la comunicación serie a 9000 baudios.
6. En `loop()`, el programa espera 100 milisegundos y después `OurModule.Ranging(CM)` mide la distancia al objeto en centímetros.
7. `map(distancia, 0, 51, 0, 180)` convierte la distancia medida, de un rango de 0 a 51 cm, en un ángulo de 0 a 180 grados.
8. `Serial.println(valor)` muestra el ángulo calculado en el Monitor Serie.
9. `Servo.write(valor)` mueve el servomotor hasta el ángulo indicado.
10. El programa espera otros 100 milisegundos y vuelve a medir la distancia.

