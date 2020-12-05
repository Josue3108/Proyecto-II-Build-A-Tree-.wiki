Algoritmos

## **Conexión Servidor-Cliente**

El servidor es programado en java. Utiliza la biblioteca java.net.ServerSocket y java.net.Socket para crear el servidor y el socket para comunicación. Se elige un puerto fijo para escuchar, el 8000. Al entrar una solicitud de conexión, este la acepta y crea el socket. Para el cliente, este es programado en C# utilizando las librerías System.Net y System.Net.Sockets. En este se crea un TcpCLient (un socket) con los parámetros de ip = 127.0.0.1 y puerto = 8000. 
 

## **Comunicación**

El server comunica mediante un json serializado todo mensaje que necesite enviar al cliente. Este json tiene un atributo llamado "tipo". El tipo puede ser: "start challenge", "token", "newScore" y "time´s up". Correspondiendo al inicio de un challenge(incluye tipo de árbol), el envío de un token (incluye tipo de árbol y valor), la nueva puntuación (incluye la nueva puntuación y el jugador al que corresponde), y la indicación que el tiempo del challenge ha terminado. El cliente envía json serializados. Estos también tienen atributo tipo: "token" (también incluye el jugador y el tipo de token), y "cantidadJugadores" (representa la cantidad de jugadores que hay en la partida. Cuando un jugador toma un token, este lo envía al servidor, y este responde con el aumento o decremento de la puntuacion. 


## **Generación de Objetos**

La pantalla de juego generará objetos aleatorios, dependiendo de un número aleatorio generado con cada iteración que realice el programa, este programa necesitará de varias variables que guarden ciertos objetos prefabricados por el sistema, los cuales serán los tokens para construir las estructuras de datos y los poderes que el jugador obtendra al recoger estos objetos. La función de este algoritmo que genera los poderes de los jugadores sera un loop que cada cierto tiempo cree un nuevo objeto de este tipo en la pantalla jugable, en el caso de la generación de los tokens, esta función se activará al recibir un mensaje del servidor que inicialice el reto.  