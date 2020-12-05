Algoritmos

## **Conexión Servidor-Cliente**

El servidor es programado en java. Utiliza la biblioteca java.net.ServerSocket y java.net.Socket para crear el servidor y el socket para comunicación. Se elige un puerto fijo para escuchar, el 8000. Al entrar una solicitud de conexión, este la acepta y crea el socket. Para el cliente, este es programado en C# utilizando las librerías System.Net y System.Net.Sockets. En este se crea un TcpCLient (un socket) con los parámetros de ip = 127.0.0.1 y puerto = 8000. 
 