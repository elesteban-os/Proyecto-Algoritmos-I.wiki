### Descripción del Problema
Mediante este proyecto se desea aplicar y profundizar conceptos vistos en clase, como estructuras de datos, para esto se quiere desarrollar un juego llamado Math Socket, el cual consiste en que dos jugadores deben lanzar un dado por turnos, para poder avanzar por un tablero que contiene diferentes tipos de casillas, que son generadas aleatoriamente al iniciar una nueva partida.

### Descripción de algoritmos realizados.
Algoritmos de la clase Interface.
-	createServer(): Función que crea un servidor al momento de presionar el botón de “crear partida”.

-	setWaitingClose(): Función que cierra labels de la espera de la unión entre sockets y abre las características de la pantalla de juego.

-	createClient(): función que crea un socket para el cliente.

-	setEnemyName(String name): función que coloca el nombre del enemigo en la interfaz.

-	setInterface(Interface inter): función que coloca la interfaz actual como atributo.

Algoritmos de la clase Server.
-	Start(int puerto, Interface inter): función que inicia el servidor con los métodos de lectura y escritura de strings.
-	startSendServ(String messaage): función que envía un mensaje por medio de los sockets.

Algoritmos de la clase Client.
-	startClient(int port, Interface interfaz): función que inicia el cliente con los métodos de lectura y escritura.
-	startSendCli(String messaage): función que envía un mensaje por medio de los sockets.

Algoritmos de la clase reader.
-	reader(DataInput Stream input, Interface interfaz): método constructor.
-	reader(DataInputStream input): método constructor.
-	getToReturn(): función que retorna el último string que retornó el reader.
-	run(): función que lee los mensajes y los descodifica. 

Algoritmos de la clase sender.
-	sender(DataOutputStream output): método constructor.
-	startSender(String message): función que envía mensajes por medio de los sockets.

Algoritmos de la clase Square.
-       Square(String kind, int x, int y): constructor que asigna el tipo de casilla y la posicion introducidos a la casilla, dependiendo del tipo de 
                                           casilla carga una imagen con la cual crea un label con las posiciones x, y introducidas.
-       getKind(): retorna el tipo de la casilla.
-       getLabel(): retorna el label de la casilla.

Algoritmos de la clase DoubleNode.
-       DoubleNode(DoubleNode p, Suare square, DoubleNode n): constructor que asigna la casilla y nodos anterior y posterior a si mismo introducidos.
-       getSquare(): retorna la casilla del nodo.
-       getPrev(): retorna el nodo anterior.
-       setPrev(DoubleNode prev): asigna el nodo introducido como el anterior a si mismo.
-       getNext(): retorna el siguiente nodo.
-       setNext(DoubleNode next): asigna el nodo introducido como el siguiente a si mismo.

Algoritmos de la clase DoubleLinkedList.
-       DoubleLinkedList(): constructor que crea una lista con cabeza y cola nulos.
-       isEmpty(): verifica si la cabeza de la lista es nula y retorna el resultado.
-       addSquare(Square square): agrega la casilla introducida al final de la lista.
-       getHead(): retorna el nodo correspondiente a la cabeza de la lista.

Algoritmos de la clase SquareFactory.
-       generateBoard(): genera un numero aleatorio, entre 0 y 6, que son las casillas trampa que se van a tener, se resta 8 menos el numero de casillas 
                         trampa obtenido para saber cuantas casillas tunel se van a tener, y se almacena que se va a tener 8 casillas reto, se entra en 
                         un for que se va a ejecutar desde que i sea 0, sumando 1 a i por iteracion hasta que i sea igual a 16 que es el numero de 
                         casillas que se necesitan, cuando i es igual a 0, agrega "goal," a un string y resta 1 a las casillas tunel obtenidas 
                         anteriormente, en la siguente iteracion no se cumplen las condiciones para generar una casilla goal, por lo que se pasa a un 
                         nuevo bloque de codigo donde se crea un booleano "generada" en falso, el cual cambia solo si se logra generar una casilla, se 
                         entra en while cuya condicion es que generada sea falso, en este se genera un numero aleatorio de 1 a 3, en el que 1 corresponde 
                         a una casilla tunel, 2 a una trampa y 3 a reto, dependiendo del numero generado, se verificaa si aun faltan casillas de ese tipo 
                         por generar(para las casillas tunel, se guarda una para poner al final), si aun faltan por generar, anade ese tipo de casilla al 
                         string, resta las casillas restantes de ese tipo y cambia generada a verdadero para salir del while, el for se sigue repitiendo 
                         hasta que se llega a i = 15 donde se hace algo similar a la primera iteracion, se agrega una casilla goal sin embargo aqui se 
                         evita agregar una coma al string.
-       createBoard(String id): recibe un string con diferentes tipos de casillas, el cual separa en un array para luego en un for agregar cada casilla a 
                                una lista, dandoles la posicion correspondiente segunel numero de casilla por el que va.

Algoritmos de la clase GameBoard.
-       GameBoard(): método constructor.

Algoritmos de la clase Movimiento.
-       Movimiento(): método constructor.
-       run(): método que permite crear el hilo y llama al método move
-       move(): método que permite realizar el movimiento de los jugadores sobre el tablero. Lo que hace es verificar el turno del jugador y en base a 
        eso se mueve cierta ficha, se hace uso de una variable line para poder saber en que fila o linea del tablero se encuentra para saber si se debe 
        mover hacia la derecha o hacia la izquierda, así mismo se debe verificar si esta en las casillas de los bordes para que pueda bajar. Esto aplica 
        para ambos jugadores.     