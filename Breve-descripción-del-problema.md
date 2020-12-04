En este proyecto se necesita desarrolla un juego parecido a Super Smash bros. Los jugadores se mueven en un plano 2D y saltan en plataformas. Estos pueden empujar a los otros para hacerlos perder puntos. Durante el juego se tienen que desplegar una serie de challenges que permiten ganar puntos. Estos challenges constan de recoger tokens que caen del cielo para formar árboles. Cada challenge pide al jugador construir un tipo de árbol específico (BTS, AVL,  o Splay)  Cada token corresponde a un tipo de árbol, y si algún jugador atrapa un token que no corresponde al árbol del challenge, este pierde su progreso.

Los personajes serán capaces de activar poderes al recoger estrellas que caerán aleatoriamente del cielo. Estos poderes pueden ser: force push, shield y air-jump.

Además el cada jugador puede escoger a un personaje, entre varios. Cada personaje tiene una habilidad en específico. 

Hay un servidor que es el que tiene que llevar el control de los árboles de los challenges, activa los challenges y envía los tokens que caen del cielo en la pantalla del juego. Este es implementado por medio de sockets. 

La interfaz y jugabilidad se desarrolla por medio de la plataforma Unity, en el lenguaje C#. 

El servidor y cliente se desarrollan en java y C# respectivamente. 