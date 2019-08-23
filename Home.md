Curso: Algoritmos y estructuras de datos
Estudiante: Natalia González Bermúdez

24 de julio del 2019
El profesor realizó una actividad con el objetivo de conocer a los compañeros a un nivel personal y no académico. Además dió una explicación del programa del curso, de la forma de evaluación y de su forma de trabajar.

26 de julio del 2019
¿Que es un objeto?
Un objeto es una unidad funcional que tiene atributos, se puede definir como algo que se pueda ver y que no realiza acciones por si solo si no que necesita que alguien interactúe con el mismo.
Un objeto tiene atributos y un comportamiento, por ejemplo un carro tiene como atributos su color, modelo, kilometraje, etc y su comportamiento es acelerar, frenar... Si hablamos de las puertas de un carro no son un atributo si no que son un subobjeto que forma parte de un objeto más grande en cambio la cantidad de puertas que tiene si son un atributo para que sea un atributo debe ser una característica variable.
Cuando hacemos algo siempre se utilizan objetos y primero identificamos el objeto, segundo las características y el comportamiento de cada objeto y por último las relaciones que hay entre ellos. Ejemplo: Hacer un queque.

¿Que es un paradigma?
Un paradigma es una forma de hacer las cosas, es una forma en la que entiendo o interpreto teorías o metodologías sobre algún tema específico en el ámbito científico.
En programación es:
	-Un estilo fundamental de pogramación.
	-Una forma para solucionar problemas con desarrollo de software y de 		 construir estructuras y elementos de los programas.
	-Es la forma en la que el lenguaje ve al mundo (Si resuelve probemas con 	 	 objetos, funciones...).

Tipos de paradigma:
-Funcional: Utiliza funciones como elemento principal para resolver problemas. Por ejemplo: Scheme, Lisp, F#.
-Imperativo: Resuelve problemas por medio de estructuras como por ejempo: C, C++, PHP.
-Lógico: Utiliza reglas como elementos principal para resolver problemas como por ejemplo Prolog.
-Orientado a objetos: Utiliza objetos como elemento principal, agrupan la información en objetos con una funcionalidad y las relacionan entre si. Por ejemplo: Java, C++, C#, Smalltalk.

¿Que es la programación orientada a objetos?
La programación orientada a objetos nos permite analizar, diseñar y construir programas a través de objetos.

Conceptos importantes:
-Abstracción: Representación no exacta de la realidad, Es la capacidad de las personas de omitir detalles para disminuir complejidad y enfocarme en lo importante. Por ejemplo las pinturas de Picasso.

31 de julio del 2019
-Encapsulación: Capacidad de ocultar atributos y comportamiento de un objeto. Propiedad de esconder información que no necesito exponer. Cuando encapsulamos simplificamos. Por ejemplo un microondas, yo manejo la interfaz pero no tengo porque saber que pasa dentro.
-Clase: Es como un molde donde uno define atributos y comportamiento que va a tener un objeto pero no define por si mismo al objeto que se va a crear esto quiere decir que por ejemplo un molde para cupcakes todos van a tener una misma estructura pero su color, sabor, etc, puede variar entre ellos.
-Atributos: Son espacios variables en la memoria.
-Métodos: Operaciones que nos permiten cambiar o interactuar con los atributos de una clase. Los métodos que estoy autorizado a ejecutar como usuario se muestran en una interfaz que es una forma de interactuar con comandos.
-Instancia: Es un objeto. El proceso de instanciación es la creació de objetos a traves de clases definidas. El cambio de una instancia no cambia las demás a no ser que se defina una forma de interacción entre ellas.
-Herencia: Es como una jerarquía y una buena forma de reutilizar código. Por ejemplo una clase "animales" que se divida en "mamíferos" y "aves", y "aves" se divide en pingüinos y loros, la clase pingüno hereda las características de animales y aves.
Está la clase padre (también llamada clase base, superclase,clase abstracta) que está sin definir y hereda atributos y métodos que pueden cambiar y las clases hijas (también llamada clases derivadas, subclase, clase concreta) que está formalmente definida y son las que pueden obtener los atributos y métodos. Los objetos se deben crear en las clases concretas.
-Polimorfismo: Si se crean varios objetos en una misma clase se pueden tratar como uno mismo aunque en realidad no lo son. Es la capacidad de tratar objetos diferentes como si fuera uno mismo.
	Sobreescritura: Capacidad de que la clase hija pueda heredar parámetros
	Sobrecarga: Cuando existen dos métodos que se llaman igual pero el 	
	programa escoge uno por el tipo de parámetro.
-Modularidad: Agrupamiento lógico de clases.


7 de agosto del 2019
Se realiza una actividad con legos para aclarar los conceptos de programación orientada a objetos, la idea era armar con legos una representación de los conceptos que fueron asignados.

Diagrama de clases y patrones de diseño
Para realizar un proyecto primero lo que hago es entender el problema, después se modela la solución que propongo y luego la implemento.
Existen metodologías para implementar un proyecto, frameworks, estándares de Java.
Unified Modeling Languaje (UML):
Es para la parte de modelado de un proyecto, se utiliza durante todo el ciclo de vida del desarrollo de software (SDLC)

9 de agosto del 2019
¿Porqué modelamos software?
Un modelo es una abstracción porque hacemos una representación de algo de la vida real. El modelado no es necesario cuando se trata de proyectos pequeños.

- Comunicar: Para comunicar la estructura y el comportamiento deseado del sistema a construir con el equipo de trabajo.
- Visualizar y controlar: La arquitectura del sistema por si hay que hacer cambios
- Entender el problema a solucionar y el sistema a construir.
- Gestionar riesgos: Identifico riesgos, los analizo y establezco planes para evitarlo, para aceptar/mitigarlo o delegarlo (como una póliza).

Modelo de dominio: En este no definimos métodos y solo se ponen clases/objetos que resuelven el problema, es decir que están relacionados con el contexto, no incluye datos específicos.
Diagramas de clase o vista estática: Se le dice vista estática porque no se ve como se comporta el sistema en el momento de ejecución. Permite capturar la estructura de los objetos, se representa una clase.
¿ Cómo se representa una clase?

¿Cómo se relacionan las clases?
Hay 5 tipos:
Asociación: _______________
Dependencia: -------------> Depende de un método o atributo de otro.
Generalización (herencia): ____________|>
Realización: --------------|> Depende de otra clase para realizar un método que no está totalmente definido (como sobreescritura)
Uso <<....>>



Asociación
Ejemplos:

Agregación: Relación débil, si el contenedor deja de existir el cliente puede seguir existiendo.

Composición: Relación fuerte, si el contenedor deja de existir el contenido también.

En ambas hay un contenedor y los contenidos

Generalización


Realización
Relación de dependencia.

Existen herramientas para crear diagramas de clase que generan código (forward engineering) o que a partir de código generan diagramas (deberse engineering). Por ejemplo: Microsoft Visio, Lucid Chart, IBM Rational Software Architect, DIA…

14 de agosto del 2019
Diseño orientado a objetos, buen diseño en POO
¿Qué es un buen diseño?
Eficaz: Que cumpla lo que se necesita
Eficiente: Que lo haga de la mejor forma posible, dependiendo del contexto.
Estética, es subjetivo.
Que se sigan buenas prácticas
El diseño inicia cuando "tengo luz verde" es decir cuando se hace el presupuesto o el pago del servicio. La fase de análisis va antes de tener el dinero y se puede cobrar luego, se ven los requerimientos, diseño e implementación.
Fases:
Modelado conceptual: Preguntas, requerimientos, entender el proceso de como funciona, entender el dominio del problema desde una perspectiva general, se pueden hacer mapas conceptuales, bocetos o diagramas de flujo no tan detallados y de muy alto nivel.
Análisis: Como se maneja los asuntos, logistica. Hacemos una investigación a profundidad para entender el problema y las user stories o historias de usuario que son: "Yo como X quiero Y para Z"
¿Quién tiene la necesidad?
¿Qué quiere?
¿Para que lo quiere? Que nos permite entregar el producto que se quiere y hacer sugerencias para mejorarlo.
        Modelo ágil: Puede tener cambios. Ej: Scram. Simplificamos la        documentación para dedicarle más tiempo a darle valor al cliente, entregables se recibe retroalimentación constante.
        Modelo cascada: Hago el producto completo y se lo entrego al cliente hasta el final.
        Prototipo: Solución muy básica para mostrar al cliente como se va a ver la solución que le voy a entregar

3. Diseño: Diagramas de clases (pero no son fijos)
Identificamos las clases (se pueden ver cómo los sustantivos de la especificación) y se hacen historias de usuario. Una clase no debe tener más de una responsabilidad.
Identificamos asociaciones que es identificar como las clases se relacionan/interactúan entre ellas. Si una clase no se relaciona con nadie no deberia existir. A partir de esto se eliminan o agregan clases.
Identificamos atributos (adjetivos) y métodos (verbos) que ocupamos de cada clase para ver cuáles aportan a la solución.



16 de agosto del 2019
**Patrones de diseño**
Son regularidades discernible de algo que otra persona hizo anteriormente, las personas ajustan soluciones que se hayan hecho antes.

En la POO los patrones de diseño son una solución general reutilizable a un problema común en un contexto específico. 
Como se comunican las clases para solucionar un problema.
Es una buena práctica que ya ha sido probada para solucionar un problema.
El primer catálogo de patrones de diseño se hizo en 1994 por Erich Gamma, Richard Helm, Ralph Johnson y John Vlissides.

Categorías:
Alcance: Hacía que está orientado el patrón, a clases (del proceso) o a objetos (a modificar).
Propósito: Que intenta hacer el patrón
Creacionales: Para crear objetos.
Estructurales: Composición de clases y objetos que necesito que trabajen juntos por un resultado.
Comportamiento: Comunicación entre objetos para obtener un resultado.
    3. Creacionales: Para abstraer el proceso de instanciación (Hacer un sistema que el proceso de crear objetos sea independiente del resto de procesos que ejecute el sistema). Encapsular conocimiento de cómo se crean esas clases concretas.




21 de agosto del 2019
Se realiza una exposición de los patrones de diseño principales.
Creacionales
Singleton:
Propósito: Asegurarnos que una clase tenga solo una instancia. Solo puedo acceder al sistema mediante esa instancia. Tiene un método que si la instancia no existe la crea y si ya existe manda la que ha sido creada.
Colaboraciones: Una clase y los clientes que interactúan con ella.
Cuando aplica: Cuando se necesita solo un punto de acceso.
Abstract Factory: 
Propósito: Proveer una interfaz para crear familias de objetos dependientes o relacionados mediante la especificación de clases concretas.
Cuando aplica: Cuando necesito configurar el sistema con múltiples familias de productos.
Facade: 
Propósito: Establecer una única interfaz de alto nivel para un conjunto de interfaces en un sistema complejo.
Colaboraciones: Los clientes se comunican con el facade que se comunica con el sistema complejo.
Cuando aplica: Cuando se quiere dar una vista simplificada al cliente de un sistema complejo, cuando tengo varias partes dependientes en un sistema y cuando quiero definir un único punto de entrada en el sistema.
Desacopla al cliente del sistema.
*Acoplamiento (Independencia entre módulos) y cohesión (dependencia entre módulos)
Ejemplo:

Adapter: 
Propósito: Convertir la interfaz de una clase en una que necesito otra clase. Clases que no podían trabajar juntas ahora si pueden.
Colaboraciones: Las clases incompatibles y la clase adapter que las comunica.
Cuando aplica: Cuando se tiene una clase que hace algo pero no funciona con otra que necesito que se comuniquen.

Comportamiento
Observer: 
Propósito: Establecer una dependencia de objetos de uno a muchos de manera que si uno cambia (el observado) notifica a los demás (observadores) que deciden si necesitan más información para saber si el cambio es relevante.
Colaboraciones: El objeto observado y los observadores
Cuando aplica: Cuando hay objetos que dependan de otro objeto.



Arquitectura: Tecnologías que se van a utilizar para dar solución a un problema. Ejemplo:
	





**Patrones de arquitectura**

MVC: Divide al sistema en 3 capas:
Modelo: Almacenamiento de los datos, base de datos.
Vista: Con quien interactúa el usuario.
Controlador: Recibe instrucciones de la vista y decide qué lógica hacer y le dice al modelo si necesita acceder o guardar información.


