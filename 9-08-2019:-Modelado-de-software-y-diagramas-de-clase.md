**9 de agosto del 2019**


Un modelo es una abstracción porque hacemos una representación de algo de la vida real. El modelado no es necesario cuando se trata de proyectos pequeños.

_¿Porqué modelamos software?_

* Comunicar: Para comunicar la estructura y el comportamiento deseado del sistema a construir con el equipo de trabajo.
* Visualizar y controlar: La arquitectura del sistema por si hay que hacer cambios
* Entender el problema a solucionar y el sistema a construir.
* Gestionar riesgos: Identifico riesgos, los analizo y establezco planes para evitarlo, para aceptar/mitigarlo o delegarlo (como una póliza).

_Modelo de dominio:_ En este no definimos métodos y solo se ponen clases/objetos que resuelven el problema, es decir que están relacionados con el contexto, no incluye datos específicos.

_Diagramas de clase o vista estática:_ 
Se le dice vista estática porque no se ve como se comporta el sistema en el momento de ejecución. Permite capturar la estructura de los objetos, se representa una clase.
¿Cómo se representa una clase?


¿Cómo se relacionan las clases?

Hay 5 tipos:

* Asociación: _______________
* Dependencia: -------------> Depende de un método o atributo de otro.
* Generalización (herencia): ____________|>
* Realización: --------------|> Depende de otra clase para realizar un método que no está totalmente definido (como sobreescritura)
* Uso <<....>>


Asociación

![Asociacion_img](![IMG_20190822_213925](https://user-images.githubusercontent.com/53326851/63643168-f2543400-c687-11e9-8dd8-1a2ac0b29016.jpg))

Ejemplos:

* Agregación: Relación débil, si el contenedor deja de existir el cliente puede seguir existiendo.

* Composición: Relación fuerte, si el contenedor deja de existir el contenido también.

En ambas hay un contenedor y los contenidos

Ejemplo de generalización:




Existen herramientas para crear diagramas de clase que generan código (forward engineering) o que a partir de código generan diagramas (reverse engineering). Por ejemplo: Microsoft Visio, Lucid Chart, IBM Rational Software Architect, DIA…
