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
