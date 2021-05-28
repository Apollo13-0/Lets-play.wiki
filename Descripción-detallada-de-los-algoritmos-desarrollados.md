**insertar descripción (Servidor, backtraking, pathfinding, genético)**

# Algoritmo Backtracking

Este tiene como propósito encontrar la primera ruta mas corta entre dos puntos, para ello utiliza una matriz con los obstáculos indicado. Es un algoritmo recursivo y finaliza hasta encontrar una ruta o al no encontrarla.

## Funcionamiento de la clase

Primero se pasa la matriz por el método `getConnectionList()` el cual retorna una lista que contiene una sub lista con las conexiones de cada punto. Seguidamente se para por el método que retorna la ruta mas corta, el cual se observa en la siguiente imagen. 

![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/shortestRoute.png)

Este método crea una lista de nodos visitados y una lista de solución las cuales son pasadas por referencia al método llamado `findRoute()` el cual se puede observar en la siguiente imagen. 

![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/findRoute.png)

El método verifica si el punto de inicio esta en la lista de nodos visitados, en el caso que no este se aplica la recursividad a partir de ese punto. en caso que retorne verdadero este lo agrega a la lista de resultado y así sucesivamente hasta que el punto de inicio y el punto final sean el mismo.    
