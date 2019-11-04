Lectura y explicación del proyecto. Actividad recreativa (Juego de ninja)

# Estructras de datos jerárquicas
## Árboles

Es una estructura de almacenamiento utilizada en programación. Combina las ventajas de los arreglos ordenados y las listas enlazadas. 
* Búsquedas rápidas. Arreglos
* Fácil insertar y eliminar. Listas

Un árbol consiste en nodos conectados por aristas.

Los nodos almacenan datos y referencias a otros nodos. Es una especialización de los grafos.

Son pequeños en el tope y conforme bajas se hacen mas grandes.

**Tipos:** 
* [Binary trees:](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Arboles/binario.jpg) Solo existe una ruta entre dos pares de nodos, solo tienen dos hijos : izquierdo, derecho, tiene niveles.


* Heap trees
* AVL
* Splay
* B, B+, B*
* Expression trees
* N-ary trees

**Usos:**
* Implementaciónde sistemas de archivos: Jerarquía para ordenar eficientemente la info de un ordenador. 
* Facilita la búqueda de información. 
* En bases de datos la info se almacena como arboles B y sus variaciones.
* Algoritmos de comprension.
* Compiladores para representar operaciones ariméticas.

**Terminología**

* Walking(recorrer): El proceso de ir de un nodo a otro y la ruta son los nodos por los que pasa.
* Root(raíz): El nodo que está arriba. Un árbol no puede tener más de una raíz. Cualquier nodo (menos la raíz) tiene una sola arista hacia arriba, es decir, solo puede tener un padre.
* Children (hijos): Un árbol puede tener una o mas lineas hacia abajo o incluso no tener lineas, los nodos que están abajo se llaman hijos.
* Leaf (nodo hoja): Nodo que no tiene hijos
* Siblings (nodos hermanos): Nodos que tienen el mismo padre.
* Length (largo de ruta): Cantidad de aristas que hay en esa ruta. Hay una ruta de largo 0 que es la que va de un nodo hacia él mismo.
* Depth (profundidad de un nodo): Largo de la ruta que va desde la raíz hacia el nodo. La profundidad de la raíz es 0.
* Height (altura de un nodo): El largo de la ruta más larga que va desde ese nodo a una hoja.
* Visited (un nodo es visitado): Cuando el programa llega al nodo y le hace una operación o una acción. Si no se le hace nada al nodo no se le considera una visita.
* Traverse a tree(recorrer el árbol): Es visitar todos los nodos del árbol.

### Arboles binarios

Un árbol es binario si tiene a los sumo 2 hijos. Todos los nodos tienen 0,1 o 2 hijos. Hijo izquierdo e hijo derecho. 

Si para todos los nodos se cumple que el hijo izquierdo es menor al nodo padre y el hijo derecho es mayor que el padre el árbol es un arbol binario de búsqueda.

En un árbol puede estar [desbalanceado](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Arboles/desbalanceado.jpg) cuando en uno de los lados hay más de 2 niveles que en el otro lado.

**Arboles binarios de búsqueda**

Normalmente se pueden implementar utilizando estructuras de datos lineales que sean dinámicos pero también se pueden utilizar arreglos.

[Ejemplo](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Arboles/ABB.jpg)

Operaciones en los Arboles binarios de busqueda

* Contains (contiene): T si tiene el elemento, F si no. Si está vacío F. Tiene un método aux que manda el elemento y la raíz.

* Compare: Si es mayor va a la derecha y si es menor a la izquierda

private boolean contains(T element, Node<T> node){

    if (node== null){

        return false;

    }else{

        int compareResult = element.compareTo(node.element);

    if (compareResult < 0)

        return contains (element, node.left);

    else if (compareResult > 0)

        return contains (element, node.right);

    else{

        return true;
    } 
}

}

* findMin/Max: Recorre los elementos y cuando no tiene nodo a la izquierda, es el menor y cuando no tiene a la derecha es el máximo. 

* insert: Si encuentra uno que ya existe manda un msj y si no recorren hasta que llega a uno que apunta a null y lo ingresa 




