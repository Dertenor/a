---
layout: default
title: "Semana 6: Brazo Robótico"
nav_order: 6
---

## Semana 4: Brazo Robótico

## Objetivo 

Aquí voy a detallar todo lo que hice para crear mi brazo robóticoy lo que aprendí en el rpoceso poruqe ciertamente fue un proyecto bastante demandante. Pero entre otras cosas ví diseño en SolidWorks, usar la cortadora láser, circuitos con arduino, programación de una arduino, hacer un circuito con mútiples elementos. En general nuestra garra funciona con tres servos potentes (mg995) para mover el brazo  y 3 servos débiles para apretar las pinzas de la garra (sg90), cada servo controlado por un potenciometro.

## Materiales

A continucación pondré todos los materiales que usé para contruir mi garra

1.- Una tarjeta arduino UNO
![componente1brazo](assets/img/brazo/tarjetaarduino.jpeg)


2.- Jumpers (tanto hembras como machos).
![componente2brazo](assets/img/Semana3/componentes/componente4.jpeg)


3.- 6 potenciometros.
![componente3brazo](assets/img/brazo/potenciometros.jpeg)

4.- 3 servomotores mg995.
![componente4brazo](assets/img/brazo/servosmg995.jpg)

5.- 3 servomotores sg90.
![componente5brazo](assets/img/brazo/servossg90.jpeg)


## Código

```yml
// C++ code
// Incluímos la librería para poder controlar el servo
#include <Servo.h>

// Declaramos la variable para controlar el servo
Servo servoMotor1; //El servomotor1 es el único mg995
int valor1;		//variable que almacena la lectura analógica raw
int pos1;        //Variable que almacena la posicion del servo

Servo servoMotor2; //A partor de este servomotor y los siguientes (2-6) serán sc90
int valor2;
int pos2;

Servo servoMotor3;
int valor3;
int pos3;

Servo servoMotor4;
int valor4;
int pos4;

Servo servoMotor5;
int valor5;
int pos5;

Servo servoMotor6;
int valor6;
int pos6;

void setup()
{
  // Iniciamos el servo para que empiece a trabajar con el pin 9
  servoMotor1.attach(3);
  servoMotor2.attach(5);
  servoMotor3.attach(6);
  servoMotor4.attach(9);
  servoMotor5.attach(10);
  servoMotor6.attach(11);
}

void loop()
{
  // leemos del pin A0 valor
  valor1 = analogRead(A0);
  //Convertimos el valor del potenciometro a una 
  //que entienda el servo
  valor2 = analogRead(A1);
  valor3 = analogRead(A2);
  valor4 = analogRead(A3);
  valor5 = analogRead(A4);
  valor6 = analogRead(A5);
  pos1 = map(valor1, 0, 1023, 10, 170);
  pos2 = map(valor2, 0, 1023, 10, 170);
  pos3 = map(valor3, 0, 1023, 10, 170);
  pos4 = map(valor4, 0, 1023, 0, 180);
  pos5 = map(valor5, 0, 1023, 0, 180);
  pos6 = map(valor6, 0, 1023, 0, 180);
  //Mandamos la posicion al servo 
  servoMotor1.write(pos1);
  // Esperamos 1 segundo
  servoMotor2.write(pos2);
  servoMotor3.write(pos3);
  servoMotor4.write(pos4);
  servoMotor5.write(pos5);
  servoMotor6.write(pos6);
  delay(20);
}
```

## Diseños en Solid Works

1.- **Caja**: Esta es la parte correspondiente a la caja o abse de nuestra pinza, la que tendrá en el interior la arduino, los cables, potenciometros, etc.

![baseppinzasolid](assets/img/brazo/basepinza.jpeg)

2.- **Brazo**: En general estas son las piezas que forman la estructura del brazo, aunque en su mayoria las pegaremos. Dato curioso: solo dos de esas piezas corresponden a eso, el resto en realidad son prototipos de piezas o partes descartadas, aunque tambien esta la garra de la pinza, esa si es importante también.

![brazogarrasolid](assets/img/brazo/brazoypinzagarra.jpeg)

3.- **Caja Pinza**: Aqui esta la estructura de una "caja" que tiene el espacio para poner los servos y unirse con la estructura del brazo.

![cajapinzasolid](assets/img/brazo/cajapinza.jpeg)

Finalmente aqui estan algunas fotos del armado final de la garra.

![pinzafoto](assets/img/brazo/pinzafoto.jpeg)

![fotogarracompleta](assets/img/brazo/fotogarracompleta.jpeg)

<iframe width="560" height="315" src="https://youtu.be/gAxGH8DShgo?si=CBIsFpLMVqqkGhew" title="Video CNC dibujando cuadrado" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen>
</iframe>

[Video por si no abre el anterior](https://youtu.be/gAxGH8DShgo?si=CBIsFpLMVqqkGhew" title="Video CNC dibujando cuadrado)

El video de la garra pasando la pelota a otra garra no lo tengo pero esta en la página de mi compañero: [**Aquí**](https://fernxndxro.github.io/portafolio-just-the-docs/semana-5/)