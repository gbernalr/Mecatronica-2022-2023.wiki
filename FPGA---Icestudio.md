Los proyectos hechos con el fin de poder prácticar el manejo más a bajo nivel usando la placa FPGA Alhambra II y con la herramienta IceStudio son los siguientes:

## Reto 1

Llamado [reto6-v3.ice](https://github.com/gbernalr/Mecatronica-2022-2023/blob/main/ice/reto6-v3.ice)

En este reto se usa un bloque de latido que envía señales cada k segundos, siendo k definido como 1.
Esto hace aumentar un contador de 3 bits que actualiza una variable que representa la posición del led dentro del bus de 8 leds que ocntiene la placa y usando un demultiplexor cada segundo avanza en uno led que se enciende:

![](https://github.com/gbernalr/Mecatronica-2022-2023/blob/main/resources/Captura%20desde%202023-01-04%2013-04-42.png)


https://user-images.githubusercontent.com/78974537/210552055-680301c1-598f-4f51-b140-34972c768415.mp4

## Reto 2

Llamado [reto6-4.ice](https://github.com/gbernalr/Mecatronica-2022-2023/blob/main/ice/reto6-4.ice)

Con los dos botones que tiene la placa FPGA se consigue avanzar y retroceder que se enciende usando además de un pulsador que envía una señal al ser presionado, un contador que es capaz de crecer y decrecer dependiendo del boton pulsado:

![](https://github.com/gbernalr/Mecatronica-2022-2023/blob/main/resources/icestudio2.png)                                                                                                                                                                                                                                                                                                                                                                                                                       

https://user-images.githubusercontent.com/78974537/210552639-f5b5dcd5-3c68-427f-b29b-13f30bb34c78.mp4

## Reto 3

Llamado [reto6-5.ice](https://github.com/gbernalr/Mecatronica-2022-2023/blob/main/ice/reto6-5.ice)

En este reto se trata de implementar dos leds que van variando su estado de encendido según el botón pulsado.


![](https://github.com/gbernalr/Mecatronica-2022-2023/blob/main/resources/icestudio3.png)      

https://user-images.githubusercontent.com/78974537/210553607-49272a64-7313-4d88-81fd-2ae3e4682b53.mp4

## Reto 4

Llamado [reto6-10.ice](https://github.com/gbernalr/Mecatronica-2022-2023/blob/main/ice/reto6-10.ice)

En este reto se representa en sistema binario y usando los leds un número entre 0 y 255 poniendolo en la constante.

![](https://github.com/gbernalr/Mecatronica-2022-2023/blob/main/resources/icestudio4.png)


https://user-images.githubusercontent.com/78974537/210554265-67852703-0fbc-4407-941e-01f1a77e2ad2.mp4

## Reto 5

Llamado [reto6-11.ice](https://github.com/gbernalr/Mecatronica-2022-2023/blob/main/ice/reto6-11.ice)

Se trata de crear en dos constantes dos numeros en binario de máximo 4 bits y unir ambas para poder representar un unico numero de 8 bits.


![](https://github.com/gbernalr/Mecatronica-2022-2023/blob/main/resources/icestudio5.png)


https://user-images.githubusercontent.com/78974537/210554843-fe1da4ce-01eb-478d-ab67-c25c5ff8f073.mp4


## Reto 6

Llamado [raton_gato.ice](https://github.com/gbernalr/Mecatronica-2022-2023/blob/main/ice/raton_gato.ice)

Trata de simular un juego en el que un encendido de led va avanzando por los 8 leds simulando que es un ratón moviéndose y el objetivo del juego es apretar el botón cuando se encuentre en el led-7 para atraparlo. Si se consigue se enciende el led TX y sino no.
El otro botón es usado para reiniciar el juego.

![](https://github.com/gbernalr/Mecatronica-2022-2023/blob/main/resources/icestudio6.png)



https://user-images.githubusercontent.com/78974537/210555519-ecd66979-c8c1-4f24-9df9-ed791d73a7f5.mp4









                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         