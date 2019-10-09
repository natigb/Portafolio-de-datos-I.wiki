# Radix Sort

Funciona muy diferente a los algoritmos anteriores, en lugar de tomar los numeros y compararlos trabaja con los dígitos de cada número.
Radix es la base de un sistema de números. Por ejemplo en el sistema decimal 10 es el radix.

Tenemos el arreglo [ 170 | 45 | 75 | 90 | 802 | 24 | 2 | 66 ]. **Agregar hojas del cuaderno**

Tiene complejidad igual al QuickSort O(log2N) pero utiliza el doble de memoria que el QuickSort

# Quick Sort

Es el más popular y en la mayoría de situaciones el más rápido y trabaja partiendo el arreglo en subarreglos. Trabaja con un pivote: imin+(imax-imin)/2) y se llama recursivamente a el mismo.

  0   1    2    3   4    5   6   7

[ 14 | 7 | 3 | 12 | 9 | 11 | 6 | 2 ] 

En el ejemplo 0+(7-0)/2 = 3

Tengo un apuntador al primero y al último. Pregunto si el i may es mayor que el pivot y los intercambiando.

Tiene la misma complejiidad que el MergeSort: O(Nlog2N)


***

##  Algoritmos de búsqueda

# Busqueda binaria

Da por hecho que se está trabajando sobre una estructura ordenada. Se va a la mitad y si es menor descarta toda la mitad que no le sirve incluyendo la posición con la que se compara y vuelve a hacer lo mismo con la parte que quedó.

Complejidad: O(logN)

# Búsqueda por interpolación

Modificación de la búsqueda binaria. Trata calcular un mejor punto de referencia o pivote. Complejidad O(n). Lo calcula como: low + ((number-array[low])*(high-low))/(array[high] - array[low])

[ 5 | 6 | 9 | 11 | 15 | 18 | 20 | 25 | 28 | 39] En este caso se acomodaría al 6


# Hash Search

El hash es una etructura que tiene una función a través de la cual puede mapear un conjunto grande de datos en un conjunto más pequeño. La función conviente llaves(identificadores d los obj que se quieren incluir) en índices. Es un método de búsqueda muy rápido.

Varias llaves pueden ser asociadas a un mismo índice, tienen slots que pueden almacenar varias llaves. Cada slot se llama bucket.

Funciones hash:

Restas sucesivas

Arimética Modular: Función modulo

Mid-Square Method: Eleva al cuadrado el valor de llave y toma los dos/tres... digitos del centro

Trucate: Ignora parte de la llave y usa el resto como el índice

Folding Method: Divide la llave en partes y le aplica operaciones ariméticas a cada una de las partes 

El problema de los hash son las colisiones: 2 llaves asociadas al mismo índice. La función se debe escoger para evitar la mayor cantidad de colisiones posibles. Hay que gestionar las colisiones para que no de tantos problemas.