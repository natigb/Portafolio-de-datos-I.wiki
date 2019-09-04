Doubled-linked lists:
El problema es que se tiene que trabajar con 2 referencia y se hace mas complejo
Los nodos son más grandes por tener 2 referencias

Para agregar un nodo se le pone el previous apuntando al nuevo nodo, luego el next del nuevo nodo apuntando al anterior y por último el head apuntando al nuevo nodo

Borrar
1. current.getprevioous.setnext=current.getnext
2.current. getnext.setprevious=current.getprevious

Lista Circular:
Es cuando la lista no tiene final porque el último referencia al primero.
El problema de tener el head en el primero es que si quiero eliminar el primero tengo que recorrer toda la lista y para resolverlo se pone en el final si necesito estar apuntando o eliminando al primero y se pone en el primero si se quiere acceder al final 
Se utiliza para aplicaciones que necesita acceder el inicio y el final
Si está ordenada es mas fácil recorrerla