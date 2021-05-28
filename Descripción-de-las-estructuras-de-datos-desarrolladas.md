# Estrucutras
Las estructuras de datos abstractas desarrolladas son:
* Lista
* Matriz C++

A continuación se explica como se utilizan dichas estructuras, para el desarrollo del videojuego.

# Lista

## ¿Dónde y por qué? se utilizan

La clase lista permite crear una lista de manera dinámica, esta funciona como una template que permite ingresar diferente tipos de datos. Se utiliza esta clase en diferentes partes del juego pero principalmente se utiliza en los algoritmos de backtraking, pathfinding A* y el genetico. Esta clase usa una sub clase llamada Node que permite almacenar los valores como tal y la clase lista se encarga de unir esos nodos. 

![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/insert.png)

por ejemplo, el método `insertFirst()` permite insertar un elemento al inicio de la lista.

***

# Matriz C++

## ¿Dónde y por qué? se utilizan
Es una matriz estática 5 filas por 10 columnas utilizada para representar el campo de fútbol del BP Game. Se decidió utilizar esta matriz para poder controlar y tener acceso a las posiciones de los obstáculos y de la bola. La posición inicial del recorrido y los obstáculos son requisitos para los algoritmos de Backtracking y Pathfinding A*, por lo que se utiliza esta misma matriz para recorrerla dependiendo del algoritmo y decidiendo un camino en la matriz para llegar a la meta. Pero antes de poder realizar se debe de crear los obstáculos de forma aleatoria en la matriz, de la siguiente manera:
![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/Matrix%20Evidence.png)

Además por medio de esta misma captura se evidencia el uso de la matriz en nuestro código. 

