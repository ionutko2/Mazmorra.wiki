## Requisitos 
Cualquier ordenador con mas de 2Gb de RAM es capaz de correr este juego.
Para ejecutar el juego se necesita tener instalado Python y la librería de la interfaz gráfica Pyqt6, para la instalación de Python recomiendo el uso de [Anaconda](https://www.anaconda.com/). También se necesita tener instalado un IDE, en mi caso usaré [Visual Studio Code](https://code.visualstudio.com/)

## Guía de instalación
1. Descarga e instalar [Anaconda](https://www.anaconda.com/).
   1. Ejecutar el archivo descargado.
   2. Pulsar Next.
   3. Pulsar I Agree. 
   4. Elegir si instalarlo solo para este usuario o para todo el equipo y pulsar Next.
   5. Elegir donde se quiere instalar y pulsar Next.
   6. Pulsar Install.
2. Instalar Python dentro de un entorno de Anaconda.
   1. Abrir Anaconda Prompt.
   2. Escribir conda install python=3.10.6.
3. En el mismo entorno instalar la librería Pyqt6.
   1. Ya con el Anaconda Prompt abierto, escribir pip install Pyqt6.
4. Ejecutar mazmorra.py.
   1. Descomprimir el archivo.
   2. Abrir la carpeta dentro de Visual Studio Code.
   3. Ejecutar el archivo mazmorra.py.

## Descripción de todos los componentes de la aplicación
![mazmorra](https://user-images.githubusercontent.com/95349866/222196486-5350d2da-67f4-4f45-8c52-3883bc6b5b18.png)
1. Botón Norte: botón que sirve para entrar a la sala Norte.
2. Botón Oeste: botón que sirve para entrar a la sala Oeste.
3. Botón Sur: botón que sirve para entrar a la sala Sur.
4. Botón Este: botón que sirve para entrar a la sala Este.
5. Texto que aparecerá para explicar cada sala.
6. En algunos mini juegos se tendrá que hacer uso de unos radiobuttons, los cuales sirven para elegir una opción entre cuatro posibles respuestas.
7. Texto que explicará como está yendo el trascurso de una sala y que debes hacer posteriormente.
8. Botón que sirven tanto como para iniciar el juego cuando se encuentra en la pantalla de inicio, como para realizar una acción del juego (depende en que juego te encuentres).
9. Botón que sirve tanto como para salir del juego cuando se encuentra en la pantalla de inicio, como para salir de una sala cuando te encuentras dentro de una.

## Descripción de los menús
_Figura1_![image](https://user-images.githubusercontent.com/95349866/222200608-47da9a5e-2db4-435e-9d27-72c49e773810.png)
_Figura2_![image](https://user-images.githubusercontent.com/95349866/222200684-e5392b90-9ecd-4449-8f8a-4ec84dce22fc.png)

Los menús se encuentran en la esquina superior izquierda(Figura1).
Dentro del menú llamado menú se encuentran dos submenús(Figura2):
1. Salir: Al hacer clic en este submenú se cierra la aplicación.
2. Ayuda: Al hacer clic en este submenú aparece un dialogo explicando como funciona la aplicación.

## Descripción de como empezar y terminar el juego

1. Para iniciar el juego hay que pulsar en jugar.
2. Posteriormente se desbloquearán los botones Norte, Este, Sur y Oeste.
3. Al pulsar en uno de ellos se entrará en una sala correspondiente al nombre del botón (no es necesario completar las salas en un orden concreto), en cada sala hay que hacer diferentes acciones para completarlas.
    1. Sala Norte: Al entrar en la sala Norte saldrá un mensaje en el que advierte de un peligro y pregunta si se quiere atacar o huir. Para atacar deberá pulsar en el botón Jugar y para huir al botón Salir. Si se decide atacar saldrá un número aleatorio entre 1 y 100 y para derrotar al monstruo se deberá sacar un mínimo de 61, mientras que el monstruo también atacará pero en su caso para derrotar al jugador deberá sacar un mínimo de 91. Si se logra sacar más de 60 se habrá completado la sala.
    2. Sala Oeste: Al entrar en esta sala hará una pregunta de manera aleatoria y se deberá responder usando los radiobuttons, hay 4 posibles respuestas pero solo una es correcta. Cuando se esté seguro de la respuesta pulsar en el botón Jugar para comprobar si es correcto. Si la respuesta es correcta la sala habrá sido completada, pero si no es correcta sacará al jugador de la sala.
    3. Sala Sur: Al entrar en esta sala mostrará un acertijo de manera aleatoria y se deberá responder usando los radiobuttons, hay 4 posibles respuestas pero solo una es correcta. Cuando se esté seguro de la respuesta pulsar en el botón Jugar para comprobar si es correcto. Si la respuesta es correcta la sala habrá sido completada, pero si no es correcta sacará al jugador de la sala.
    4. Sala Este: Al entrar en la sala Este se deberá intentar abrir un cofre, para abrir el cofre se tendrá que sacar un número aleatorio del 1 al 100, si ese número es mayor a 63 la sala será completada, sino se tendrá que esperar 20 segundos para volver a intentarlo, durante esos 20 segundos todos los botones serán bloqueados.
4. Cuando las cuatros salas sean completadas aparecerá un diálogo informando de que el juego ha sido completado.

## Descripción de un ejemplo completo de cómo se podría jugar (y ganar) una partida

1. Pulsar jugar.
2. Entrar sala Norte.
3. Pulsar jugar, sacar 80 y completar sala.(Sacar 80 es aleatorio, se deberá sacar más de 60 para completar sala)
4. Entrar sala Sur.
5. Elegir respuesta correcta, pulsar jugar y completar sala.(Para completar sala se deberá acertar la respuesta)
6. Entrar sala Este.
7. Pulsar jugar, sacar 75, y completar sala.(Sacar 75 es aleatorio, se deberá sacar más de 63 para completar sala)
8. Entrar sala Oeste.
9. Elegir respuesta correcta, pulsar jugar y completar sala.(Para completar sala se deberá acertar la respuesta)
10. Juego completado.