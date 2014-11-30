# Technical

* How to create a Scala project from scratch?
* Which Life Cycle tool should we use? sbt? maven?
Sbt seems to use apache ivy underneath, and it is maven compatible.
* Genetic algorithm and programming to develop new robot generations.
* 


# Functional

* Optimal algorithm for space traversal.
* A way for each robot to know its position in places where there's no magnetic field or external references.
* Kind of sensors to ship in.
* How to simulate batteries consumption to calculate robot's energy drain.
* Identification of the full swarm, (collective), part of it (sub-collective) and each robot (individual).
* Means for grid calculation to provide complex operations joining different collective member forces.
* How to define collective, sub-collective and individual targets.
  * How to define robot "satisfaction" due to target completion (individual and collective).
  * How to define a target hierarchy (commanded orders, tactical temporal targets, structural targets like energy conservation).
  * Target transfer
  * Target assignment (request for candidates, availability, best candidate)
  * Result / satisfaction transmission
* Individual / sub-collective available functionalities register and catalog.
* Planning algorithm to develop dynamical evaluation of alternatives.


# External references

* [Learn](http://learnxinyminutes.com/docs/scala/) Scala in 10 minutes (incomplete)
* [Learn if you already knew Java](http://docs.scala-lang.org/tutorials/scala-for-java-programmers.html) trough the official documentation.
* Scala [style guide](http://docs.scala-lang.org/style/)
* Scala [cheat sheet](http://docs.scala-lang.org/cheatsheets/).
* [Example](http://blog.papauschek.com/2014/02/scala-akka-workshop-evolving-robot-actor-cluster/) of virtual robot using Scala and Akka 
* [Scala y Mindstorms](http://stackoverflow.com/questions/7620137/can-i-develop-lego-mindstorms-in-scala) en StackOverflow
