
# Warshall

Calcula una matriz de rutas P (cierre transitivo) de un grafo G de n vertices representado por su matriz de adyacencia.
Nos dice si hay comunicación o no entre dos nodos. Calcula si hay ruta o no pero no sabe cual es la mejor. Para grafos dirigidos

* P0[i,j]: Se pone un 1 si hay un arco entre Vi y Vj, 0 si no.
* P1[i,j]: 1 si hay comunicacion de Vi a Vj que pase por V1, 0 si no hay arco.


# Árboles de expasión mínima (Minimal Spanning Tree)

Una tarea muy común es determinar si un grafo es conectado, mediante los árboles de expasión mínima. Para grafos no dirigidos. Un MSP es un subconjunto de un grafo que está conectado y no tiene ciclos. Esto significa que:

* Si el grafo tiene n vertices, el arbol va a tener n-1 aristas.
* Existe una única ruta entre cualquier par de vértices en el árbol.
* Si agrego una arista en cualquier lado, va a causar un ciclo.

Si logro que todos los vertices en el grafo esté en el árbol quiere decir que el grafo es conectado es decir existe una ruta entre cualquier par de nodos.

Para obtener el árbol tengo 2 opciones:

1. Algoritmo de Prim: El árbol va armandose en diferentes etapas, en cada etapa escojo un vertice como raiz y voy agrefando aristas y el vertice al arbol. El algoritmo en cada iteracion va a tratar de agregar el que tenga menor costo de las opciones que tenga disponibles.

2. Kruskal: Ordena las aristas de menor a mayor y va aceptando las aristas si no causan un ciclo. Mantiene un bosque o conjunto de árboles. Si agregar conexión entre u y v y ya ambos nodos pertenecen a un árbol no se agrega porque formaría un ciclo. Deben pertenecer a un mismo árbol para poder juntarlos. Si u v no estan en el mismo se pueden conectar. 

Actividad 4

