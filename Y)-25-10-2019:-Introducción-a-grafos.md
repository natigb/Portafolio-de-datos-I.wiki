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

Un nodo es adyacentes si se comunica directamente.

Un grafo con pesos asignados a las aristas se tiene un grafo al que se le asocia un peso a cada una de las aristas que es el costo asociado a pasar de ese vértice a otro.

![WeightedGraph](http://wiki.oia.unsam.edu.ar/_detail/algoritmos-oia/graph_5_.png?id=algoritmos-oia%3Agrafos%3Aarbol-generador) 

Los nodos tienen un grado, en los no dirigidos es la cantidad de aristas que contiene V. Cuando es un grafo dirigido tenemos un grado de input(las aristas que están llegando a ese vértice) y uno de output(cuales están saliendo)