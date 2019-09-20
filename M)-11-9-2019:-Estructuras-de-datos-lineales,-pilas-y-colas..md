Se realiza la revisiòn del quiz de Listas Enlazadas

***

## ¿Que es una pila? 

Es una estructura que me permite acceder a un solo item de una estructura (el último en ser agregado). Si se remueve el primer item de una pila ya puedo trabajar con el siguiente. Trabajan con LIFO (Last In First Out).

Los procesadores utilizan pilas, los compiladores lo utilizan para que el compilador pueda interpretar esas instrucciones del procesador.

**Tienen tres operaciones fundamentales:**

1. Agregar (siempre en el tope): push
2. Extraer el último: pop
3. Consultar al último: peek 

Asumamos que tenemos la estructura:
64, 92, 3, 14, 27, 49(top)
***
push(15): 64, 92, 3, 14, 27, 49, 15(top)

push(7): 64, 92, 3, 14, 27, 49, 15, 7(top)

peek(92): Solo se puede acceder al último

pop(7):  El pop no lleva parámetros de entrada

pop(92): El pop no lleva parámetros de entrada

peek(): Va a devolver al que está en el tope pero no lo saca de la pila (El 7 en este caso)

***

_**Implementación de una pila utilizando arreglos**_

class Stack{

private int maxSize;

private int top; Guarda la referencia del último elemento

public void push(Object newObject){

    if (top< maxSize){

        this.stackArray [++top] = newObject;//Incrementa la variable y luego la utiliza

    }else{

        throw new Exception("Stack is full");
}

}

public Object pop(){

    return this.stackArray[top--];//Utiliza la variable y luego la decrementa

}

public Object peek(){

return this.stackArray[top];

}

}
***
_**Implementación de pilas con listas enlazadas**_

peek() es un getHead()

pop() es deleteFirst()

push() es insertFirst(newElement)


***

## ¿Que es una cola (Queues)?

Similar a una pila pero trabaja con FIFO (First In First Out). Las colas se utilizan en varios contextos por ejemplo un Sistema Operativo que es una cola de ejecución, las colas de impresión imprime al primero que se manda. Permiten 3 operaciones:

1. Enqueue (push): Agrega al final de la estructura
2. Dequeue (pop): Saca al primero
3. Peek: Consulta al primero

Tengo un arreglo de 10 posiciones: Del 0 al 9
vacia, vacia, vacía, 12, 80, 6, 32, 79, vacia, vacia(top): Hace enqueue en las últimas vacías y después se devuelve al inicio a ver si hay espacio

class Queue{

    private in maxSize;

    private Object[] queueArray;

    private int front;

    private int rear;

    private int nItems;

    public void enqueue(Object element){

        this.front = (this.front +1)%this.maxSize;

        this.queueArray [this.front]=element;

        this.nItems++;

}

    public Object dequeue(){ 

        Object toReturn= this.queueArray[this.rear];

        this.queueArray[this.rear]= null;

        this.rear = (this.rear + 1)% this.maxSize;

        this.nItems--;

        return toReturn;
}
}


Colas de prioridad, agrego al final y atiendo al primero la diferencia es el encolar porque los elementos se ordenan a con una llave. Al frente de la fila voy a tener elementos con mayor prioridad. Entre más pequeña la prioridad, más rápido lo atiende.