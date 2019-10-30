Como se calcula la ruta más corta de u nodo a cualquier otro? Con Dijkstra en cada nodo, pero hay una mejor solución

## Ruta más corta: Floyd

El algoritmo de Floyd es para calcular la ruta más corta de cualquier nodo hasta cualquier otro. Representa el grafo como una matriz de pesos. También genera una matriz D donde cada posición indica la ruta mas corta para ir de Vi a Vj. Si tengo 6 nodos, genero 7 matrices. Cada vez que creo un vértice nuevo se genera una matriz. Se pone el peso del arco de vértice a vértice o infinito si no hay arco.

Para la matriz Q, conforme manipulo la matriz D, si hago un cambio tengo que reflejar el cambio en Q. Se pone 0 si i=j(diagonal) o si el la matriz D hay un infinito, de otra forma se pone i(identificador del vértice)