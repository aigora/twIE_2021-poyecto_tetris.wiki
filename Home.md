**OBJETIVOS Y RESULTADOS**

Nuestro proyecto ha consistido en la creación del conocido videojuego "PONG" en Arduino. Los componentes que lo forman son:
1. Panel LED de 8x8 donde se verá el juego.
2. Un joystick mediante el cual se elige el jugador en el menú y, además moverá la pala hacia arriba o hacia abajo para evitar que la bola pase.
3. Una pantalla LCD que muestra la información del menú y la puntuación del jugador.
4. Un lector para la tarjeta micro SD.

Nuestros objetivos iniciales fueron hacer un juego funcional con un menú simple que registrara la puntuación de cada jugador y la máxima puntuación lograda.

En cuanto al resultado final, el juego en sí es satisfactorio ya que funciona correctamente y hemos conseguido delimitar correctamente todos los posibles casos de rebote de la bola con las paredes y la pala. Por otro lado, el único problema ha sido no conseguir guardar la máxima puntuación en la tarjeta micro SD, aunque la tarjeta se inicializa correctamente no es capaz de crear el archivo .txt y como consecuencia no consigue guardar la puntuación.


**TUTORIAL DE USO**  

Al iniciar el Arduino, lo primero que aparece es la inicialización de la tarjeta micro SD. A continuación, aparece el mensaje de elegir jugador, debemos presionar el joystick y se mostrará un menú donde elegiremos el jugador oportuno. Una vez elegido el jugador se iniciará el juego, este consiste en mover la pala izquierda para evitar que la bola se salga de la pantalla y devolvérsela al rival con lo que sumaremos un punto. La pala del contrincante sigue el movimiento de la bola por lo que es imposible ganarla, por tanto el juego consiste en apuntar la máxima puntuación posible.


**EXPLICACIÓN DEL CÓDIGO**





![](https://github.com/aigora/twIE_2021-poyecto_tetris/blob/master/Images/Centro%20pala.mov)




