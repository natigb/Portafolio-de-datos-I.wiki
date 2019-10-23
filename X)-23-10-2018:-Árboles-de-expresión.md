# Expression Tree

Una expresion es una secuencia de tokens. Componentes léxicos que siguen unas reglas específicas.

Un árbol de expresion es un árbol binario que sigue las siguientes propiedades:

* Las hojas son operandos
* La raíz y nodos internos son operadores
* Cada subarbol es una subexpresion en la que la raíz es un operador.

Normalmente usados en compiladores para representar las expresiones del leguaje de programación en memoria. Abre parentesis cada vez que detecta que el nodo es un operador.Existen varias formas de recorrer el árbol:

* Infijo (en orden): Si hay operador abre parentesis, método con izquierdo, raiz, derecho
IMAGEN 
* Posfijo
* Prefijo