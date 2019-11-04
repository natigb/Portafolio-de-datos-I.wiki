**21 de agosto del 2019**

Se realiza una exposición de los patrones de diseño principales.

_1. Creacionales_

* Singleton:

Propósito: Asegurarnos que una clase tenga solo una instancia. Solo puedo acceder al sistema mediante esa instancia. Tiene un método que si la instancia no existe la crea y si ya existe manda la que ha sido creada.

Colaboraciones: Una clase y los clientes que interactúan con ella.

Cuando aplica: Cuando se necesita solo un punto de acceso.

* Abstract Factory: 

Propósito: Proveer una interfaz para crear familias de objetos dependientes o relacionados mediante la especificación de clases concretas.

Cuando aplica: Cuando necesito configurar el sistema con múltiples familias de productos.

* Facade: 

Propósito: Establecer una única interfaz de alto nivel para un conjunto de interfaces en un sistema complejo.

Colaboraciones: Los clientes se comunican con el facade que se comunica con el sistema complejo.

Cuando aplica: Cuando se quiere dar una vista simplificada al cliente de un sistema complejo, cuando tengo varias partes dependientes en un sistema y cuando quiero definir un único punto de entrada en el sistema.
Desacopla al cliente del sistema.
(Acoplamiento (Independencia entre módulos) y cohesión (dependencia entre módulos))

[Ejemplo](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/facade.jpg)

* Adapter: 

Propósito: Convertir la interfaz de una clase en una que necesito otra clase. Clases que no podían trabajar juntas ahora si pueden.

Colaboraciones: Las clases incompatibles y la clase adapter que las comunica.

Cuando aplica: Cuando se tiene una clase que hace algo pero no funciona con otra que necesito que se comuniquen.

_2. Comportamiento_

* Observer: 

Propósito: Establecer una dependencia de objetos de uno a muchos de manera que si uno cambia (el observado) notifica a los demás (observadores) que deciden si necesitan más información para saber si el cambio es relevante.

Colaboraciones: El objeto observado y los observadores

Cuando aplica: Cuando hay objetos que dependan de otro objeto.

[Ejemplo](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/observer.jpg)


***


Arquitectura: Tecnologías que se van a utilizar para dar solución a un problema. 

[Ejemplo](https://github.com/natigb/Portafolio-de-datos-I/blob/master/img/42258cab-e795-4a73-bdc8-a019f80de873.jpg)
	


Patrones de arquitectura

MVC: Divide al sistema en 3 capas:

* Modelo: Almacenamiento de los datos, base de datos.
* Vista: Con quien interactúa el usuario.
* Controlador: Recibe instrucciones de la vista y decide qué lógica hacer y le dice al modelo si necesita acceder o guardar información.
