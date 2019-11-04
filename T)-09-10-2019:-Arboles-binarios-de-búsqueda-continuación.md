Mas operaciones del ABB

* [Delete:](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Arboles/elimABB.jpg) Es la operación más compleja. Se encuentra el nodo y hay que considerar 3 escenarios:  

_Que sea una hoja_: Si no tiene hijos nada más se le dice al padre que apunte a vacío.

_Que tenga un hijo_: Si tiene un hijo, se borra y el hijo pasa a ser hijo del padre del nodo a eliminar

_Que tenga 2 hijos_: Se remplaza el nodo a eliminar por el más pequeño que esté en el subarbol derecho o por el nodo más grande al lado izquierdo

Actividad para despertarse


***

# Arboles AVL (Adelson-Velskii and Landis):

Es un ABB que tiene una condición de balanceo que nos va a asegurar que en los 2 lados del árbol se mantenga al mismo nivel y que la complejidad se mantenga O(logN).

La altura de un árbol es el nivel máximo +1. Para que sea AVL se compara la cantidad de aristas para llegar al nodo hoja que este mas abajo en el lado izquierdo con el lado derecho y si la diferencia es igual o menor a 1, si es un árbol AVL



Un árbol desbalanceado podría eventualmente convertirse en una lista. Para que esté balanceado perfecto todos los nodos hoja están en el mismo nivel.

Cada AVL va a tener un factor de balanceo: **_La altura del subarbol derecho - la altura del subarbol izquierdo_**. Puede ser 0, 1 y -1.

[Ejemplo](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Arboles/ABBAVL.jpg)

Insertar nodo: Insertar el nodo puede hacer que ocurra una violación en la condición de AVL que es que el factor de 1,0 o -1 y si ocurre una violación tiene que modificarse y hacerse una rotación. Lo que se revisan son los nodos que están en la ruta del nodo que se insertó.

Para insertar se sigue el mismo proceso. El nuevo nodo se inserta como hoja y con un factor de balanceo de 0 y se sigue la ruta para verificar que la adición no haya afectado el factor de balanceo de los nodos anteriores.

Hay varios casos que desbalancean el árbol y se solucionan con rotaciones:

[Left-left](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Arboles/AVLleft-left.jpg) o right right: Se aplica una [rotacion sencilla](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Arboles/AVLRSimple.jpg).

Left right, right left: Se aplica una [rotación doble](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Arboles/AVLRDoble.jpg). 