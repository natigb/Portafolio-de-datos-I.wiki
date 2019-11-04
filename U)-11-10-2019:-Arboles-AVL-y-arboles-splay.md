Inserción en un árbol AVL: 

Hay varios casos que desbalancean el árbol y se solucionan con rotaciones:

* Left left o right right: Se aplica una rotacion sencilla.
* Left right, right left: Se aplica una rotación doble

Cada vez que se ejecuta la rotación hay que validar si el árbol quedó balancado

### Rotación simple.

**Caso left- left**

n.left = n1.right

n1.right = n;

n=n1;

[Ejemplo](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Arboles/AVLleft-left.jpg) 

**Caso right- right**

n.right = n1.left

n1.left = n;

n=n1;

### Doble rotación

** Caso right-left **

n1.left = n2.right;

n2.right = n1;

n.right = n2.left;

n2.left = n;

n = n2;

** Caso left-rigt **

n1.right = n2.left;

n2.left = n1;

n.left = n2.right;

n2.right = n;

n = n2;


***


# Splay Tree

Es una implementación más eficiente del BST que se enfoca en reducir el tiempo de acceso.

Splay es entender. Siempre que se consulta o se hace una acción en un nodo el árbol splay se reorganiza de manera que ese nodo pase a ser la raíz para que los elementos que se utilizan más frecuentemente queden en la raíz.

No hay altura o balanceo de datos.

Tiene tres tipos de rotaciones:

* Zig o rotacion simple: Cuando x no es raíz y lo necesitamos rotar, si el padre de x es la raíz se rota x y la raíz. Es igual a la rotación simple de AVL

[Ejemplo](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Arboles/Splay.jpg)

* [Zig-Zag](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Arboles/zigzag.jpg): Involucra a un nodo X, un nodo padre de X (P) y un nodo abuelo de X (G), con la condición que X debe ser hijo derecho y P un hijo izquierdo. De lo contrario es un Zag-Zig.

* [Zig-Zig](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Arboles/zigzig.jpg): Tenemos los nodos P y X y ambos son hijos izquierdos (X de P y P de G). Buscar como funciona a nivel de lógica 

Operaciones de Splay Trees:

* Insertar: Si yo inserto un elemento, ese nuevo elemento se debe convertir en la raíz
* Find: Si hago una búsqueda y lo encuentro, el nodo que encontré es la raíz. Si la búsqueda no es satisfactoria el último nodo comparado pasa a ser raíz.
* FindMin/FindMax: Cuando encuentro el mínimo o el máximo, pasan a ser la raíz.
* DeleteMin:Ejecuta un findMin, el mínimo pasa a ser raíz por lo que no tengo hijo izquierdo entonces utiliza su hijo derecho como raíz.
* DeleteMax:Ejecuta un findMax, el maximo pasa a ser raíz por lo que no tengo hijo derecho entonces utiliza su hijo izquierdo como raíz.
* Remove: Accede al nodo y lo lleva a la raíz, elimina la raíz y quedan 2 subárboles L y R, encuentra el máximo de L y como no tiene hijo derecho y R se convierte en su hijo derecho.


