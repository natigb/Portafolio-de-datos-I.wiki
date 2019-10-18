# B-trees

Los árboles B son arboles de orden m, entonces es un arbol m-ario. Tiene las siguientes propiedades:

* Todas las hojas tienen que estar en un mismo nivel.
* Todas las páginas internas excepto la raíz tienen un máximo de m ramificaciones y un mínimo de m/2 ramificaciones.
* La cantidad de llaves a lo interno de cada página debe coincidir con la cantidad de ramificaciones-1. Si hay 7 ramificaciones en una página deben haber 6 llaves a lo interno.
* Lo que esté a la izquierda debe ser menor a la llave y a la derecha mayor
* La raíz puede tener un máximo de m ramificaciones pero si puede tener menos de m/2 ramificiaciones.
* Siempre está perfectamente balanceado.
* Los nodos son llamados hojas.
* El propósito es reducir la profundidad para reducir el impacto de los accesos al disco.

La idea es tratar de medio llenarlo para que no se convierta en solo un ABB. El orden debe coincidir con los tamaños del bloque del disco.

Operaciones:
- Insertar: Primero busca la llave en el arbol que se quiere. Va a extistir una ruta a esa llave como el ABB y si no estuviera la busqueda va llegar a un nodo hoja y si existe no permite volver a insertar. Si la página es una hoja y no está llena se puede ejecutar la operación pero si está llena, se ejecuta la operación de split. Split es separar la página en 2 mirades y el que estuviera en la mitad de ellos pasa para arriba y se podría propagar hasta la raíz.
_ Eliminar: Hay 6 casos:

1. Caso 1: Donde la llave que se quiere eliminar esta en un nodo x que es una hoja y tiene mas de m/2 -1 llaves. Simplemente se elimina porque no afecta la estructura del árbol.
2. Es un nodo padre y a su hijo le sobra una llave entonces se elimina el padre y se cambia por su sucesor

** Variaciones de los árboles B **

# B+ Tree

* Los datos que tienen información se almacenan en los nodods hoja.
* Los que tienen llaves permiten establecesr una ruta para llegar a los nodos con información
* Las hojas tienen puntero a su hermano derecho

# B*Tree
* Cada nodo excepto la raíz y las hojas tienen (2m-1)/3 hijos.
* La raíz tiene al menos 2 y a lo sumo 2((2m-2)/3))+1 hijos
* Todas las hojas en el mismo nivel
* Cualquier nodo que no sea hoja y tiene k hijos puede tener k-1 llaves.
* La inserción es más lenta porque no hace el split como en el árbol B. Hace corrimiento de todas las estrucuturas para insertar un elemento