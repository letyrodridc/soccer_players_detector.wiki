Soccer Players Detector

# Introduction

En el presente trabajo se estudia la utilización de una combina-
ción de estos algoritmos para la detección de jugadores en videos de
fútbol en tiempo real.

La naturaleza de una solución en tiempo real hace que se cuente
de un espacio de tiempo pequeño situado dos frames consecutivos
en el cual se deberá llevar adelante todo el procesamiento necesario.
Por lo cual, se hace conveniente la utilización de un lenguaje cercano
a la arquitectura de la computadora, como el lenguaje ensamblador,
que permita operar las imágenes en forma más rápida.

En particular, se desarrollaron implementaciones de estos algo-
ritmos en Intel x64 usando la arquitectura SIMD y fueron probados
en una computadora con microprocesador Intel Core i3.


2.
Análisis del problema
2.1.
Limitación en tiempos de procesamiento
El objetivo del trabajo es detectar eficientemente los jugadores
en un video de partido de fútbol de una transmisión de televisión.
Campo de juego: Frames que muestran el campo de juego y
los jugadores. Este es el tipo de frame principal a analizar.
El proceso principal esta hecho en C++ utilizando la librerı́a
OpenCV mediante la cual se abre el video, se determina el tamaño
de cada frame y los FPS.
Luego, se va leyendo imagen por imagen. Cada una es enviada
para su análisis en Assembler y devuelto el resultado al C++ donde
se procede a su visualización. Este proceso debe llevar exactamente
1/FPS segundos por frame para que el video sea mostrado en pan-
talla en velocidad normal.
Esos 1/FPS segundos van a estar compuestos por el tiempo
de procesamiento de la imagen en Assembler, y en caso que sobre
tiempo, un tiempo de espera idle.
Hichada: Tomas de la tribuna (descartar)
Por ejemplo, un video de 25 FPS va a tener que mostrar las
imágenes cada 1/25 segundos (40 milisegundos) y ese será el máxi-
mo tiempo que podrá tardar la detección de los jugadores. Si el
procesamiento en Assembler tardara 25 milisegundos, habrı́a 15 mi-
lisegundos de espera antes de mostrar el siguiente frame.
Si tardara más, serı́a imposible cumplir con el requerimiento de
FPS del video, dando un efecto de lentitud en la ejecución del video.
2.2.
Dificultades en la detección de los jugadores
A fin de quedarse únicamente con los jugadores de fútbol, dentro
de cada imagen va a haber una variedad de elementos a descartar:
hinchada, arcos, lineas del cesped, carteles de publicidad, arbitros,
pelota, pasto, papelitos, etc.
La estrategia de detección de jugadores debera sortear dic

Solución propuesta
Una solución tentativa al problema propone la aplicación de
forma ordenada de una serie de filtros que van eliminando los obje-
tos no deseados de la imagen para quedarse con aquellos que sean
jugadores de fútbol.

