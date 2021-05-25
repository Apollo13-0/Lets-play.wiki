# ¿De qué trata?

Build a Tree es juego de retos, basado en Super Smash Bros, pero a diferencia de Smash este juego no es juego de peleas si no juego de retos  o "challenge", gana el jugador quede en pie o tenga más puntos gana el juego. 


# ¿Cómo funciona el gameplay?

Los jugadores iniciarán con 0 puntos, cada cierto tiempo se activara un evento de "challenge", en ese momento los jugadores se les asigna un árbol el cual tienen que construir con sus nodos respectivos, cada árbol consta de 5 nodos. 

Los nodos de los árboles caen durante el "challenge" en un tiempo aleatorio. Si un jugador toma los nodos de otro árbol, este pierde el progreso que tiene hasta ahora. El  "challenge" termina cuando un jugador complete su árbol.

Con el fin derrotar a otros jugadores estos pueden, empujarlo para que caigan de la plataforma y sean el único en la plataforma y ganen el juego debido a que es el último en quedar de pie.


También existen los poderes que se encarga de darle mejoras al jugador estos son:
* push: permite empujar al otro jugador más con fuerza
* shield: es un escudo que repele los empujes
* jumper: permite tener 4 saltos extra.


***



# Aspectos técnicos del proyecto

El lenguaje que se utiliza para desarrollar el proyecto es C++ y C#, además se utiliza Unity para el desarrollo de la interfaz, además de importar las bibliotecas externas:

* nlohmann/json



La comunicación todos los eventos del juego, se realiza por una comunicación de Sockets de C++ y C#. Los eventos los envía de son enviados desde un Servidor echo en C++. El cliente, desarrollado en C#, interpreta los datos y realiza todo el despliegue gráfico del juego mediante Unity.

# Implementacion de objetivos del curso 

Para el desarrollo del proyecto se utiliza las prácticas de programación de:

* Implementar algoritmos genéticos, pathfinding y backtracking en el lenguaje de programación C++.
* Diseñar la solución de un problema mediante OOP aplicada a C++.
* Implementarun diseño OOP en el lenguaje de programación C++.
* Implementar patrones de diseño en el lenguaje de programación C++.

Por último para la planificación y modelización del proyecto se realiza con Jira.