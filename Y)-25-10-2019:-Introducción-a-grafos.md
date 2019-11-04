# Grafos

Estructuras de datos generales que normalmente tienen varias aplicaciones: En sociología (redes criminales) , en química, geografía, ingeniería eléctrica e industrial.

## Grafo G

Agrupa física o conceptualmente entidades. Un grafo está compuesto de:

* Vértices, nodos o puntos que representan cada una de las entidades.
* Aristas, arcos o lineas que representan la relación entre los nodos.

Un grafo se denota como G = {V, A}, donde V son los vértices y A son las relaciones entre los vértices (como pares ordenados)

Un grafo puede ser:

* No dirigido: Es bidireccional. Puedo ir de A a C y de C a A
* Dirigido: Si presenta dirección. Puedo ir de A a C pero no de C a A

![Ejemplodegrafo](https://www.google.com/search?q=grafos+dirigidos&rlz=1C1GCEA_enCR792CR792&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjHhJf7tLjlAhWys1kKHbcUDwMQ_AUIEigB&biw=1920&bih=969#imgrc=A71fgBbMkFvbqM:)

### Conceptos

* Un nodo es adyacentes si se comunica directamente.

* Un grafo con pesos asignados a las aristas se tiene un grafo al que se le asocia un peso a cada una de las aristas que es el costo asociado a pasar de ese vértice a otro.

[WeightedGraph](http://wiki.oia.unsam.edu.ar/_detail/algoritmos-oia/graph_5_.png?id=algoritmos-oia%3Agrafos%3Aarbol-generador) 

* Los nodos tienen un grado, en los no dirigidos es la cantidad de aristas que contiene V. Cuando es un grafo dirigido tenemos un grado de input(las aristas que están llegando a ese vértice) y uno de output(cuales están saliendo).

* Una ruta P es un conjunto de vértices que se visitan para ir del vértice inicial al vértice final. Si los vértices son diferentes la ruta es una ruta simple. Si se pasa 2 veces por el mismo nodo ya no es una ruta simple.

* Un ciclo es una ruta simple que inicia y termina en el mismo nodo.

* DAG es un grafo direceto acíclico que tiene la característica de ser un grafo en donde no existen iclos. Se puede dar seguridad de que no aparece ningún ciclo

* Grafo conectado es un grafo en donde exista una ruta para ir de un nodo a otro para ir a cualquier otro nodo. Como llegar de A a C a través de B.

* Grafo fuertemente conctados: Grafo conectado y también dirigido.

El grafo se puede implementar de dos maneras: Con arreglos bidimensionales o matriz de adjacencia o con listas enlazadas llamadas listas de adyacencia.

Si el grafo es denso (muchos arcos) mejor una matriz de adyacencia y si no es denso mejor una lista enlazada.

[1. Matriz de adyacencia:](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Grafos/MatListdeAdj.jpg)

Los nodos pueden represenarse por una matriz A y para llenarla se coloca:

Un 0 si no hay un arco entre ellos y un 1 si tiene un arco. También en caso de que tengan un peso en lugar de de poner un 1 se pone el peso

[2. Lista de adyacencia:](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Grafos/MatListdeAdj.jpg)

Cada nodo representa un elemento 


### Recorrer un grafo:

Es visitar todos los nodos iniciando de un nodo específico.

- [Breadth First](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Grafos/Recorrer.jpg): Utiliza una cola que almacena los vértices marcados. Procesados en FIFO
- [Depth First](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Grafos/Recorrer.jpg): Utilizauna pila. LIFO para procesar el orden. 

## Dijkstra
Edsger Dijkstra

Uno de los problemas mas comunes es determinar la ruta más corta entre un par de nodos. El largo de la ruta es sumar los pesos.

El algoritmo encuentra la ruta más corta de un nodo origen a cualquier otro. Es un algoritmo ávido voraz que selecciona la mejor solución en cada paso.

[Ejemplo gráfico del algoritmo](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Grafos/Dijkstra.jpg)