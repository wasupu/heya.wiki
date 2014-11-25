# Técnicas
* ¿Cómo crear desde cero un proyecto scala?
* ¿Qué herramienta de ciclo de vida usamos? ¿sbt? ¿maven?
Sbt parece que utiliza apache ivy por debajo, y es compatible con maven.
* Genetic algoritm and programming to develop new robot generations.
* 


# Funcionales

* Mejor algoritmo para poder recorrer el espacio.
* Manera en que cada uno de los robots determina su posición en lugares donde de no hay brújula o referencias externas.
* Tipos de sensores que embarcaremos.
* Como simular la batería para calcular la energía que gasta el robot.
* Identificación del robot (individuo), y del enjambre o parte (colectivo y sub-colectivos).
* Mecanismos de cálculo en grid para realizar operaciones complejas entre los diferentes miembros del colectivo.
* Cómo definir el objetivo del individuo, de sub-colectivos y del colectivo.
  * Cómo definir la "satisfacción" del robot por la tarea cumplida (individual y colectiva)
  * Cómo definir objetivos a diferentes niveles (órdenes recibidas, objetivos temporales tácticos, objetivos estructurales como conservación de la energía)
  * Transferencia de objetivos
  * Asignación de objetivos (request for candidates, availability, best candidate)
  * Transmisión de resultados / satisfacción
* Registro y catalogación de funcionalidades disponibles por individuo / sub-colectivo
* Algoritmos de planificación para evaluación dinámica de alternativas.


# Referencias externas

* [Aprende](http://learnxinyminutes.com/docs/scala/) Scala en 10 minutos
* [Chuleta](http://docs.scala-lang.org/cheatsheets/) de Scala
* [Ejemplo](http://blog.papauschek.com/2014/02/scala-akka-workshop-evolving-robot-actor-cluster/) de robot con Scala y Akka 
* [Scala y Mindstorms](http://stackoverflow.com/questions/7620137/can-i-develop-lego-mindstorms-in-scala) en StackOverflow

# Target Oriented Programming (TOP)
TOP aims to be a higher abstraction than Actor pattern. Dig into the details in [its own page](https://github.com/wasupu/heya/wiki/TOP-(Target-Oriented-Programming)).