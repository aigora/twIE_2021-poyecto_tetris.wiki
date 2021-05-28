**OBJETIVOS Y RESULTADOS**

Nuestro proyecto ha consistido en la creación del conocido videojuego "PONG" en Arduino. Los componentes que lo forman son:
1. Panel LED de 8x8 donde se verá el juego.
2. Un joystick mediante el cual se elige el jugador en el menú y, además moverá la pala hacia arriba o hacia abajo para evitar que la bola pase.
3. Una pantalla LCD que muestra la información del menú y la puntuación del jugador.
4. Un lector para la tarjeta micro SD.

Nuestros objetivos iniciales fueron hacer un juego funcional con un menú simple que registrara la puntuación de cada jugador y la máxima puntuación lograda.

En cuanto al resultado final, el juego en sí es satisfactorio ya que funciona correctamente y hemos conseguido delimitar correctamente todos los posibles casos de rebote de la bola con las paredes y la pala. Por otro lado, el único problema ha sido no conseguir guardar la máxima puntuación en la tarjeta micro SD, aunque la tarjeta se inicializa correctamente no es capaz de crear el archivo.txt y como consecuencia no consigue guardar la puntuación.

![](https://github.com/aigora/twIE_2021-poyecto_tetris/blob/master/Images/Inicializacion%20sd.gif)


**TUTORIAL DE USO**  

Al iniciar el Arduino, lo primero que aparece es la inicialización de la tarjeta micro SD. A continuación, aparece el mensaje de elegir jugador, debemos presionar el joystick y se mostrará un menú donde elegiremos el jugador oportuno. Una vez elegido el jugador se iniciará el juego, este consiste en mover la pala izquierda para evitar que la bola se salga de la pantalla y devolvérsela al rival con lo que sumaremos un punto. La pala del contrincante sigue el movimiento de la bola por lo que es imposible ganarla, por tanto el juego consiste en apuntar la máxima puntuación posible.


**EXPLICACIÓN DEL CÓDIGO**

En lo referido a los rebotes de la bola con la pala del jugador encontraremos tres casos:
1. Que rebote en el centro de la pala: en este caso la bola rebotará en horizontal.
```
if (columna == pala) {
   direccion_horizontal = 1;
   direccion_vertical = 0;
}
```
![](https://github.com/aigora/twIE_2021-poyecto_tetris/blob/master/Images/Centro%20pala.gif)

2. Que rebote a los lados de la pala: en este caso la bola rebotará en diagonal.
```
else if (columna == pala + 1  columna == pala - 1) { 
      direccion_horizontal = 1;

      if (direccion_vertical == 0) {
        direccion_vertical = columna - pala;

       if (columna == 0  columna == 7) { //Rebote con las paredes
          direccion_vertical = -direccion_vertical;
    }
  }
}
```
![](https://github.com/aigora/twIE_2021-poyecto_tetris/blob/master/Images/Extremo%20pala.gif)

![](https://github.com/aigora/twIE_2021-poyecto_tetris/blob/master/Images/Extremo%20pala%202.gif)

3. Que rebote en el lateral de la pala: en este caso la bola rebotará siguiendo la misma trayectoria que ya traía.
```
else if ((columna == pala + 2 && direccion_vertical == -1) ||
        (columna == pala - 2 && direccion_vertical == 1)) {
      direccion_vertical = -direccion_vertical;
      direccion_horizontal = 1;

      if (columna == 0  columna == 7) { //Rebote con las paredes
        direccion_vertical = -direccion_vertical;
  }
}
```
![](https://github.com/aigora/twIE_2021-poyecto_tetris/blob/master/Images/Rebote%20borde%20pala.gif)



Cuando la bola rebota con la pala contrincante, esta rebotará de manera aleatoria.
```
if (fila == 6) {
    direccion_horizontal = -1;
    direccion_vertical = random(-1, 2);

    if ((columna == 0 && direccion_vertical == -1) || 
        (columna == 7 && direccion_vertical == 1)) { //Caso particular rebote en esquinas
      direccion_vertical = -direccion_vertical;
    }
}
```
![](https://github.com/aigora/twIE_2021-poyecto_tetris/blob/master/Images/Oponente.gif)



Una demostración de una partida completa:

![](https://github.com/aigora/twIE_2021-poyecto_tetris/blob/master/Images/Completo.gif)








