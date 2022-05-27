# **INTRODUCCIÓN**

Bienvenido a wiki del trabajo Scape Jail University.

Aquí hemos propuesto un juego de Scape Room, donde el usuario deberá pasar todas las pruebas propuestas por nosotros para obtener las llaves del juego y salir de la cárcel. El objetivo principal es crear un juego de entretenimiento para el usuario, este juego está pensado para gente que ya tiene cursado al menos hasta segundo de secundaria, pues puede que haya algunas partes que sean más difíciles de comprender.

# **DESCRIPCIÓN DEL TRABAJO**

Este programa consiste en superar unas pruebas de nivel, de las distintas modalidades académicas que se pueden presentar en forma de juego, para que aquellas personas que se quieran meter en la universidad:

1. Puedan tener una mejor capacidad de cálculo mental o percepción matemática (prueba de matemáticas).
2. Puedan tener conocimientos de fórmulas físicas básicas así como reacción a preguntas trampas sencillas (prueba de física).
3. Puedan tener vocabulario relacionado con las técnicas de representación gráfica, en el ámbito de representación y acotación de la figuras que se representen (prueba de dibujo).
4. Puedan desenvolverse en pruebas de entretenimiento como un ahorcado y un hundir la flota (pruebas de biología y recreo).

Este programa se divide en siete archivos punto c, estos son `Principal.c`, `Menu.c`, `PruebaFisica.c`, `PruebaMates.c`, `PruebaDibujo.c`, `PruebaBiologia.c` y `PruebaRecreo.c`:
Cada uno de estos archivos representan una funcionalidad del programa que se explicará a continuación.
También se han empleado diversos ficheros para almacenar información y no cargar al programa, estos ficheros son los siguientes:

1. Para la prueba de matemáticas, se ha almacenado, las respuestas de los sudokus, para que luego se compare con el valor introducido por el usuario, esto implica una forma más veloz de lectura y menos carga para el programa. Los ficheros empleados son: "Mates1.txt", "Mates2.txt" y "Mates3.txt",
2. Para la prueba de dibujo las definiciones de las palabras a buscar estarán almacenadas en el fichero correspondiente, para que sea más legible el código, en estos ficheros son "Dibujo1.txt", "Dibujo2.txt", "Dibujo3.txt".
3. Existe un fichero en el cual se almacenan los datos del usuario que se dispone a enfrentarse a las pruebas dentro del menú. Dicho fichero se llama "Misdatos.txt".
 
## **Explicación de los archivos**

### **Prueba de biología**
Esta prueba consiste en el clásico juego del ahorcado. Consta de tres palabras posibles relacionadas con la temática de biología de las cuales sale una de forma aleatoria para ser resuelta. Al igual que en el resto de pruebas existen tres niveles de dificultad: fácil, medio y difícil. En el modo fácil el usuario tiene ocho intentos para resolver el ahorcado con la ventaja de que la palabra a descifrar tiene alguna o algunas letras descubiertas. El modo de dificultad media consta de las mismas oportunidades que el modo fácil con la diferencia de que todas las letras de la palabra están ocultas. Por último, el modo difícil será igual al medio pero con la mitad de intentos posibles, es decir, cuatro.
**Funciones**: 
1. Prototipo: `void ahorcado(int a)`. Esta función recibe un numero entero que representa el número de fallos que lleva hechos el usuario y va dibujando la horca en función de los mismos. Es usada en los modos fácil y medio ya que en estos dos modos el número de fallos necesarios para que el dibujo del ahorcado se haya completado son los mismos (ocho).
2. Prototipo: `void ahorcadodif(int a)`. Realiza la misma tarea que la función anterior pero tan solo es usada en el modo difícil ya que el número de fallos necesarios para que se complete la horca es la mitad (cuatro).

### **Prueba de física**
En esta prueba el usuario deberá responder a tres preguntas sobre esta temática. Cada pregunta cuenta con un banco con tres cuestiones posibles que salen aleatoriamente en cada una de las preguntas a responder. 
**Funciones**:
Las tres funciones empleadas en esta prueba son usadas para resolver algunas de las preguntas planteadas. Una de ellas resuelve un problema de tipo MRUA (prototipo: `float posicion (float tiempo1, float tiempo2)`), otra para resolver una cuestión sobre la energía cinética (prototipo: `float energia (float masa, float velocidad)`) y la última resuelve un problema donde se calcula la fuerza necesaria para mover un cuerpo a cierta velocidad (protoripo: `float fuerza (float masa2, float aceleracion)`).

### **Prueba de matemáticas**
La prueba de matemáticas consiste en la resolución de un sudoku de dimensiones 9x9. Hemos desarrollado tres sudokus posibles de los cuales le saldrá aleatoriamente uno al usuario. Las tres dificultades de esta prueba se diferencian en el número de intentos con los que el usuario cuenta para resolverlo, siendo 10 en el modo fácil, 5 en el medio y 3 en el difícil. En esta prueba, además, se han usado ficheros para representar cada sudoku.
**Funciones**
1. Prototipo: `int zeros(int sudoku[9][9], int fila, int columna, int V)`. Esta función mete en el sudoku los ceros que el usuario debe completar con números del 1 al 9.
2. Prototipo: `void imprimir_matriz(int sudoku[9][9], int fila, int columna, int V)`. Esta función es la encargada de dibujar el sudoku que el usuario ha de rellenar. Al igual que en la función anterior recibe un número entero aleatorio entre 1 y 3 (int V) para seleccionar el sudoku a resolver.

### **Prueba de recreo**
En la prueba de recreo se deberá ganar en el clásico juego de mesa hundir la flota aun que no tal y como lo conocemos. No es el juego de uno contra uno al uso, sino que al usuario se le presenta un mapa de 5x5 casillas donde tendrá que localizar los barcos ocultos(7 de las casillas contienen barco).Al igual que en el sudoku, las tres dificultades se diferencian en el número de intentos de los que goza el usuario para resolver el mapa: en el modo fácil con 20 intentos; en el medio, 15 y en el difícil, 10.
**Funciones**
1. Prototipo: `int casillero(int fila, int columna)`. Esta función contiene el mapa con los barcos y comprueba si en la casilla seleccionada por el usuario (fila y columna) hay o no un barco. Si en la casilla seleccionada hay barco la función devuelve un 1, en el caso contrario un 0.
2. Prototipo: `void numeroscasillero(int t[5][5], int x, int y)`. Esta función es la encargada de dibujar el mapa que se presentará primeramente como un tablero lleno de ceros y de modificarlo en función de si el usuario ha alcanzado un barco o ha fallado.

### **Prueba de Dibujo**
Para superar la prueba de dibujo el usuario deberá resolver una sopa de letras la cual contiene palabras relacionadas con la temática de dibujo técnico. Al igual que la mayoría de nuestras pruebas existen tres sopas posibles que al usuario le pueden salir. El usuario recibirá una serie de definiciones que corresponden a cada palabra de la sopa. El nivel de dificultad hará variar la cantidad de intentos con los que el usuario dispone: fácil (10), medio(5) y difícil(3).
**Funciones**
1. Prototipo: `void crucigrama(int n)`. Esta función representa las definiciones de las palabras de la sopa, las cuales están guardadas en diferentes ficheros "Dibujo1.txt", "Dibujo2.txt" y "Dibujo3.txt".
2. Prototipo: `void dibujo(int n)`. Esta función dibuja la sopa de letras en cuestión. El entero "n" que recibe, al igual que la función anterior es el que selecciona cuál de las tres sopas es la que se ha de resolver.
3. Prototipo: `int comprueba(int n, int numerodib, char const *word)`. Esta función es la encargada de comprobar que la palabra introducida por el usuario está contenida dentro de la sopa.

### **Archivo menú**
La parte del menú del programa se encarga de preguntarle al usuario una serie de información relacionada con el jugador o jugadores. Estos son: nombre del equipo, número de integrantes del equipo y datos sobre cada jugador. Estos datos son guardados en un fichero llamado "Misdatos.txt". Para almacenar los datos de cada jugador se emplea una estructura donde se guardan su nombre, apellidos, edad y ocupación (estudio, trabajo o ninguna).

### **Archivo principal**
En esta parte del programa es en la que desarrollan cada una de las pruebas del scaperoom. Comienza preguntando al usuario el grado de dificultad en el que quiere jugar (int modo) además de si quiere seleccionar la opción de "randomizarlo", es decir, que le salga cada prueba en orden aleatorio. Después de haber seleccionado el modo de dificultad y si se quiere jugar en orden o no, empiezan a desarrollarse las pruebas. Dentro del código de este archivo cada prueba aparece como una función que se ejecuta (Ejemplo: `int pruebaFisica(int modo)`) y al acabar su ejecución esta devuelve un entero en función de si se ha superado o no la prueba. Las funciones de cada prueba devuelven un 1 si "la llave ha sido conseguida" y un 0 si no. Cuando el usuario consigue todas las llaves, es decir, que todas las funciones prueba han devuelto un 1, el usuario habrá conseguido salir de la Scape Jail University.


