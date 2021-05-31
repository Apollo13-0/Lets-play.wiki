# BP game

Uno de los principales objetivos del proyecto es realizar un juego basado en un futbolín de modalidad máquina versus jugador, con el objetivo de que el individuo que llegue a la cantidad de goles establecida es el ganador. Para la máquina se implementará un algoritmo de Backtracking para determinar la mejor ruta para anotar un gol, en el caso del jugador se aplicará un algoritmo de Pathfinding A* para sugerirle la ruta más corta para la anotación. 


# Genetic Puzzle

Otra parte esencial del proyecto es la creación de un programa que reciba una imagen para su fragmentación en n partes con el fin de desordenar las partes que conforman la imagen y hacer un rompecabezas, el cual será ordenado por un algoritmo genético de la manera más óptima que pueda encontrar.


***



# Aspectos técnicos del proyecto

El lenguaje que se utiliza para desarrollar el proyecto es C++ y C#, además se utiliza Unity para el desarrollo de la interfaz, además de importar las bibliotecas externas:

* nlohmann/json
* tinyxml
* opencv



La comunicación todos los eventos del juego, se realiza por una comunicación de Sockets de C++ y C#. Los eventos los envía de son enviados desde un Servidor echo en C++. El cliente, desarrollado en C#, interpreta los datos y realiza todo el despliegue gráfico del juego mediante Unity.

***

# Implementacion de objetivos del curso 

Para el desarrollo del proyecto se utiliza las prácticas de programación de:

* Implementar algoritmos genéticos, pathfinding y backtracking en el lenguaje de programación C++.
* Diseñar la solución de un problema mediante OOP aplicada a C++.
* Implementarun diseño OOP en el lenguaje de programación C++.
* Implementar patrones de diseño en el lenguaje de programación C++.

Por último para la planificación y modelización del proyecto se realiza con Jira.