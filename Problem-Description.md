### Problem Description
The goal of this project is to apply and deepen on the concepts seen during lessons, like data structures, developing a game called Math Socket, that consists in two players rolling a dice per turn to be able to move forward through the gameboard, which has different square boxes generated randomly at the start of the game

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
-	sender (DataOutputStream output): método constructor.
-	startSender(String message): función que envía mensajes por medio de los sockets.

 