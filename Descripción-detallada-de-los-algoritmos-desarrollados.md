**insertar descripción (Servidor, backtraking, pathfinding, genético)**

# Algoritmo Backtracking

Este tiene como propósito encontrar la primera ruta mas corta entre dos puntos, para ello utiliza una matriz con los obstáculos indicado. Es un algoritmo recursivo y finaliza hasta encontrar una ruta o al no encontrarla.

## Funcionamiento de la clase

Primero se pasa la matriz por el método `getConnectionList()` el cual retorna una lista que contiene una sub lista con las conexiones de cada punto. Seguidamente se para por el método que retorna la ruta mas corta, el cual se observa en la siguiente imagen. 

![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/shortestRoute.png)

Este método crea una lista de nodos visitados y una lista de solución las cuales son pasadas por referencia al método llamado `findRoute()` el cual se puede observar en la siguiente imagen. 

![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/findRoute.png)

El método verifica si el punto de inicio esta en la lista de nodos visitados, en el caso que no este se aplica la recursividad a partir de ese punto. en caso que retorne verdadero este lo agrega a la lista de resultado y así sucesivamente hasta que el punto de inicio y el punto final sean el mismo. 

# Servidor

Esta función inicia un socket server que se encarga de escuchar en un puerto especificado por el programdor en código esperando cualquier mensaje mandado por un cliente. 

## Funcionamiento de la clase
Los mensajes son mandados en forma de string con formato Json. No solamente recibe el mensaje, si no que también lo descodifica y comprende y envía una respuesta al cliente dependiendo de las acciones que se debieron tomar.

![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/Server1.png)
![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/Server2.png)

# Pathfinding A*

Es un algoritmo desarrollado para la detección más corta desde el balón hasta la portería de la computadora. Para detectar este camino recibe una matriz cargada con los obstáculos y va decidiendo el camino dependiendo de peso que conlleva hacer cada acción. 

## Funcionamiento de la clase
Para hacer un movimiento en diagonal en la matriz cuesta 1.4 y un movimiento en horizontal o vertical solamente 1, se decidieron estos valores en base a que la bola necesita más potencia para viajar en diagonal que en horizontal o vertical. El algoritmo va eligiendo padres dependiendo de su heurística para revisar los nodos adyacentes y calcular sus heurísticas para elegir al próximo padre. Estos padres se van guardando en una lista (Closed List) al igual que los nodos a los que ya se les calculo la heurística se guardan en otro (Open List).

![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/AStar1.png)

![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/AStar2.png)

![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/AStar3.png)

 El algoritmo finalmente retorna el camino que encontró en forma de una lista con las posiciones de los nodos en la matriz. Lista creada en el siguiente método
![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/MakePath.png)


# Algoritmo Genético 

Un algoritmo genético trata de replicar el modelo de selección natural que propuso Darwin. Este modelo básicamente dice que, dentro de una población, los individuos que sobreviven son aquellos que están más adaptados al medio. El algoritmo genético se utiliza para resolver problemas de búsqueda y optimización pues se basan en hacer evolucionar poblaciones de soluciones hacia valores óptimos del problema. 

## Funcionamiento de la clase 
Se interpreta como una matriz de números el rompecabezas a armar con la clase `GAPad`, el algoritmo tiene la capacidad de desordenar el rompecabezas por su cuenta con un propio método llamado `suffle()`. 

**Foto de Pad y shuffle**
![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/GAPad.png)

![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/shuffle().png)

Con el rompecabezas ya creado y barajado se emplea un `Genetic Solver` encargado de inicializar la población original

**Foto de Solver**

![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/solver.png)

Luego se hace un cruce de los individuos para mezclar los genes que posee cada uno y así dar paso a una nueva generación.

**Foto cross over**
![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/cross_over.png)

Esta nueva generación se emplea en el calculo del error tanto el asociado a la matriz como al asociado al largo del gen del cromosoma

**Foto calculate error**
![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/calculate_error.png)

Seguidamente, se determina el mejor individuo en base a el error calculado con anterioridad. El propio algoritmo encuentra una solución al rompecabezas cuando el error asociado a la matriz es 0, a pesar de que no siempre encuentra la respuesta correcta, determina una respuesta óptima al finalizar las iteraciones máximas con el individuo que posea menor error.

**Foto calculate error**
![](https://github.com/Apollo13-0/Lets-play/blob/master/Wiki/select_best.png)
   
