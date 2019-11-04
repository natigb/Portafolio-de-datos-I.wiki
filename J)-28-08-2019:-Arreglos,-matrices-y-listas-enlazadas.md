(Explicación del proyecto)


**Arreglos:**

Para acceder se pone el nombre[Indice] y si quisiera editar la posición nombre[indice]= elemento_nuevo.
Si se necesita cambiar el tamaño del arreglo se debe crear uno nuevo y copiar la información. En la memoria cada posición del arreglo debe estar en espacios secuenciales de memoria.

Cuando se quiere insertar un elemento entre elementos existentes se deben mover los índices que estan después de la posición en donde se quiere insertar.


**Matrices:**

Es un arreglo de arreglos o un arreglo bidimensional.

Se declara:

int[][] nums = new int[5][4]; _El 5 son las filas y el 4 las columnas_


**Listas enlazadas**

Es una estructura de datos lineal donde cada elemento (nodo) es un objeto separado y no necesariamente está adyacente (secuencialmente) en memoria.

Características:
* Es una estructura de datos dinámica:
1. A diferencia de un arreglo la cantidad de elementos de esta lista no es fija.
2. Se pueden agregar y eliminar nodos bajo demanda.
3. Cualquier aplicación que necesite gestionar un número de elemento que no están definidos.
4. El nodo contiene información del dato que se está almacenando y tambien una referencia al nodo siguiente es decir la dirección de memoria en la que se encuentra el otro nodo.
5. El último nodo de la lista apunta a null

[Como se representa una lista.img](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/listas/representarlista.jpg)

Para insertar otro nodo se debe crear uno auxiliar para poder llegarle a los demás nodos. [Como insertar un elemento en una posición dada.img](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/listas/insertarenindexlista.jpg)

[Para eliminar un nodo.img](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/listas/eliminarenindexlista1.jpg)

[Eliminar primer nodo.img](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/listas/eliminarprimero%20lista.jpg)

Si hay un espacio de memoria que no se esté referenciando el recolector de basura de Java lo borra. Para que Java no borre la lista hay que definir una cabeza de la lista.

Hay muchas maneras de implementar listas enlazadas. 

Código de un nodo:

class Node{

    private Object data;

    private Node next;

    public Node(Object data){
        
        this.next= null;

        this.data = data;
        }
    
    public Object getData(){
   
        return this.data;

    }
  
    public void setData(Object data){

        this.data = data;

    }

    public Node getNext(){

        return this.next;

    }
    
    public void setNext(Node node){

        this.next = node;

    }

}
   



Código de una lista enlazada:

class LinkedList{

    private Node head;

    private int size;

    public LinkedList(){

        this.head= null;

        this.size = 0;
    
    }

    public boolean isEmpty(){

        return this.head == null;

    }

    public int size(){

        return this.size;

    }

    public void insertFirst(Object data){

        Node newNode = new Node(data);

        this.head = newNode;

        this.size++;

    }

    public Node deleteFirst(){

        if (this.head != null) {
            Node temp = this.head;
    
            this.head = this.head.next;

            this.size--;

            return temp;

        }else{

             return null

        }

    } 

}




