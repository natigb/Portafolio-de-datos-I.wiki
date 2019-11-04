## ¿Que es un algoritmo?

Un algoritmo es un conjunto de instrucciones precisas y finitas que al ejecutarse permiten resolver un problema. No deben tener ambigüedad.

En un algoritmo se busca que sea efectivo y después se trata de mejorarlo y hacerlo eficiencia.

Análisis de algoritmos: Para escoger una variable y en base a eso evaluarlos. Quien es más eficiente.

Existen varios factores que afectan al rendimiento de una máquina al correr un algoritmo: Sistema Operativo, habilidad del desarrollador, el compilador. 

Para evaluar complejidad:
1. Tiempo: CPU
2. Espacio: RAM, Disco Duro

Formas de hacer análisis de algoritmos

*Modelo empírico: (bench mark)Mas sencillos, aporta menos. comparo los algoritmos. Se deben correr en el mismo ambiente. 

*Modelo simulacional: Definir casos de pruebas y a partir de los resultados se hace un analisis de ambos algoritmos. Vemos como se comporta. Más exactos pero es imposible definir casos de prueba para todo el flujo del algoritmo.

*Modelo analítico: Es matemático, puedo evaluar casi todos los posibles escenarios.

Normalmente se evalúan por tiempo, tratar de determinar cuanto timpo tarda en ejecutarse pero el tiempo está asociado al CPU. Ciclos de reloj del CPU: Cuantas instrucciones puede ejecutar.

Cualquier arquitectura tiene un conjunto de operaciones (sumar,restar...) el tiempo t que tarda en ejecutarlas depende de la arquitectura. En un analisis evaluamos cuantas instrucciones elementales está ejecutando el algoritmo.

Operaciones de corrimiento
Operaciones lógicas: and, or
: Cuando se retorna o se llama un método
Asignaciones: Cuando se le da valor a una posicion de un arreglo, acceso a estructuras indexadas.

***

**Algoritmos de ordenamiento**

La importancia es que yo pueda facilitar las búsquedas de esa información. Primero se debe saber la cantidad de datos y cual es la condición con la que voy a comparar los dos elementos, cual criterio voy a utilizar para ordenar.


Determinamos la complejidad según la cantidad de comparaciones que realizan.

Existen varios tipos:

# Selection Sort: 

Busca en una lista al menor y lo pone en otra lista y lo "tacha". Eso es ineficiente porque utliza 2 estructuras. El selection sort utiliza solo una porque busca al menor y le hace un swap.

Big O (Notación asintótica): ((n^2)-n)/2 se toma el de mayor complejidad entonces es n^2 

[Iteracionse (ejemplo)](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/Ordenamiento/selection.jpg)



