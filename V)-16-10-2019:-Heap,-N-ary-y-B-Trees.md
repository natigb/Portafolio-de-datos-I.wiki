# Heap Tree

Un árbol que se puede implementar con colas de prioridad. Se puden meter cosas en el stack y el árbol por lo que hay que manejar bien la memoria ya que el stack crece hacia abajo y el heap crece hacia arriba.
No puede tener más de dos hijos.
[El heap; ](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Arboles/Heap.jpg)
* Es completo: Completa y correctamente lleno, leyendo de izq a der, de arriba hacia bajo cuando encuentre un nodo vacío no hay más nodos después de él.
* Debe implementarse con arreglos: Que la información del heap se guarde en u arreglo
* Satisfaga la condición del heap: Cada nodo satisface la condición que las llaves de los nodos son mayores que las llaves de sus hijos.

La raíz es el nodo con la mayor llave.

¿Porque el heap para colas de prioridad?
Rápida inserción

Como se encuentra el padre de un nodo: La fórmula (k - 1)/2 donde k es la posición. Para el hijo izquierdo es (k*2)+1 y el derecho es (k * 2)+2.

Por ser una cola de prioridad el que tiene mayor llave es el elemento con más prioridad que es el que está en la raíz. No tiene find porque solo interesa trabajar a la raíz.

* Eliminar: Se elimina la raíz, luego se mueve el ultimo nodo a la raíz y se hacen swaps de ese nodo hacia abajo para dejarlo en una posición que cumpla la condición del heap.
* Insertar: El nuevo nodo se va insertar en la primera posición disponible del árbol pero puede violar la condicion del heap. Se hacen swaps con el padre hasta que se cumpla la condición (Los swaps son más fáciles porque solo tiene que tomar en cuenta al padre).


***


# N-ary Trees

El nombre implica que cada nodo puede tener una cantidad cualquiera de hijos. También conocido como árbol general, árbol no binario o árbol k-ario. 

Para acceder a los hijos de un padre hay un método para acceder el hijo más a la izquierda y para acceder al hermano a la derecha. [Ejemplo](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Arboles/N-ary.jpg)


***


# B-trees

 Todos los árboles anteriores han sido almacenados en memoria principal. Existen árboles que se implementan en disco duro. Hay casos en que la data crece y ya la máquina se queda sin memoria entonces se almacena en un disco duro y tengo más capacidad de almacenamiento preo la velocidad de lectura es muy poca, gano en almacenamiento pero pierdo en rendimiento. DEbe posicionar la cabeza de lectura y escritura a lo que se quiere leer y hay que esperar a que transforme los pulsos electromagnéticos a 1s y 0s.

Por eso se necesita una estructura que minimize el impacto de ese tiempo de latencia. La estructura de datos que se utiliza son los [árboles B](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Arboles/B.jpg).