Nos dan la lista [18, 11, 5, 27, 49, 34, 8, 32, 3, 29] para ordenarla por medio de Selection Sort, Bubble Sort y Insertion Sort.

Selection Sort:
* Comparaciones: 45
* Swaps: 8

Insertion Sort:
* Comparaciones: 28
* Swaps: 22

Bubble Sort:
* Comparaciones: 45
* Swaps: 22

# Shell Sort:
 
Descubierto por Donald L Shell, basado en insertion sort con una caracteristica que mejoró el rendimiento y funciona para listas de tamaño medio. Se define un h y se van comparando saltandose esos elementos (si h es 4 compara [0] y [4], [1] y [5]...), después se divide la h a la mitad hasta que llega a uno y funciona como el bubble sort y cuando hace swap se devuelve para saber si el número está bien acomodado.

Hay diferentes complejidades por la cantidad de formas que hay de calcular h.

# Merge Sort:

Divide el arreglo y la divide en mitades, luego la divide de nuevo, en forma recursiva hasta que llega a descomponerse en unidades básicas, elementos que pueda comparar y una vez que están descompuestos empiezan a comparar y los va uniendo.Complejidad de O(Nlog2N)
