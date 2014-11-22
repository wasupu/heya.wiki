# Técnicas
* ¿Cómo crear desde cero un proyecto scala?
* ¿Qué herramienta de ciclo de vida usamos? ¿sbt? ¿maven?
Sbt parece que utiliza apache ivy por debajo, y es compatible con maven.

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
TOP (Programación Orientada a Objetivos) pretende ser una abstracción superior del paradigma de actores que desarrolla los siguientes principios:

* Los Actores manejan una jerarquía de Objetivos (Targets) dinámicos y priorizables.
* Los Criterios (Criteria) de priorización de Objetivos también pueden ser dinámicos y priorizables. Cada Criterio cuantifica en su evaluación un valor aplicable a una relación de orden en los Objetivos.
* Los Actores serán capaces de ciertas Capacidades (Capabilities) dictadas por su configuración física (puede moverse, tiene cámara para ver), que podrán ser dinámicos (reconfiguraciones, fallos físicos) y tendrán definido un coste de uso (energético, de tiempo) para su evaluación en los Criterios.
* Los Actores serán capaces de ciertas Habilidades (Abilities) dictadas por su aprendizaje (sabe calcular tal cosa) que podrán ser dinámicas (aprendizaje, olvido) y tendrán definido un coste de uso (energético, de tiempo) para su evaluación en los Criterios. Todas las Habilidades pueden ser replicadas, lo que también tendrá definido un coste de uso, que puede implicar a intermediarios en la replicación.
* Los Actores manejan ciertas Variables (Variables) a disposición de sí mismos y de terceros. La ejecución de Capacidades y Habilidades puede modificar las Variables de un Actor. Un Actor puede consultar el valor de una Variable de otro puntualmente, de manera continua (streeaming) o como resultado del disparo de una variación definida (event trigger) que se evaluaría en el Actor propietario de la Variable. Las Variables se referenciarán como recursos de un Actor, aunque su tamaño puede exceder la capacidad de un Actor y manejarse internamente entre varios de manera transparente, y cualquiera de ellos puede hacer de proxy para acceder al dato completo.
* Los Actores manejarán un subconjunto de Variables ligadas a los Objetivos que cuantifican su consecución a lo largo de su jerarquía llamadas Satisfacción (Satisfaction). La pondración de todas las satisfacciones frente a la cuantificación de sus criterios define la Satisfacción Global. Todas las Satisfacciones son utilizables en la realimentación de las cuantificaciones.