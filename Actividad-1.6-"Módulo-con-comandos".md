
# INSTITUTO TECNOLÓGICO Y DE ESTUDIOS SUPERIORES DE MONTERREY EN PUEBLA
## Profesor Emmanuel Torres Rios
## Juvenal Rafael Mercado Cano A01730700					
## Raymundo Ortiz Salazar A01731327 
## Jesús Flores Bibiano A01327143

La actividad 1.6 consiste en trabajar con Arduino y las 4 matrices de leds de 8 x 8 y establecer el uso de comandos por serial para controlarlo.

Para el ejercicio que se propone, vamos a definir instrucciones de control como las siguientes:
-Escribir mensaje
-Limpiar pantalla 
-Pausar pantalla 
-Desplegar mensaje de memoria de captura
-Desplegar únicamente animación

### Introducción
En esta práctica se nos encargó realizar un programa que pudiera mostrar un mensaje en una matriz de 4 módulos de leds 8x8, a su vez ser capaz de cambiar este según se requiera y tener una animación preprogramada que se pueda activar cuando se pida por el usuario. Para desarrollar este programa se utilizara un arduino como unidad central que se encargará de alimentar y controlar la matriz de leds. Se programa con la IDE de arduino y se utiliza la librería “LEDMatrixDriver” para controlar la matriz.  

### Desarrollo

### Materiales
Arduino Uno
Módulo de 4 matrices led 8x8

### Software
Arduino IDE

### Conexiones
CK = 13
DIN = 11
GND = GND
Vin = Vout

### Código
Librerias

`#include <LEDMatrixDriver.hpp>`

Variables 
``
