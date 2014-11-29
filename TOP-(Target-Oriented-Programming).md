# TOP principles

TOP (Target Oriented Programming) expands the Actor pattern in a higher abstraction according to the following principles:

* Actors handle a dynamic and priorizable **Target** hierarchy.

* Target priorization **Criteria** can be dynamic and priorizable as well. Every Criteria evaluation quantifies a value which is applicable to a Target order relationship.

* Actors will be capable of some **Capabilities**, defined by its physical configuration ("it can move", "it has a camera to see"...), which would be dynamic (reconfigurations, physical failures...) and will have an usage cost linked to it (energetic, timely...) to be evaluated through Criteria.

* Actors will be capable of some **Abilities** acquired through learning ("it knows how to calculate such thing") which can be dynamic as well (learning, forgetting...) and will have an usage cost linked to it (energetic, timely...) to be evaluated through Criteria. All Abilities can be replicated, which will have yet another usage cost, eventually implying third party costs applicable to the replication task.

* Actors handle some **Data**, available to itself and to third parties. Capabilities and Abilities execution can modify Actor's Data. An Actor can read other's Data punctually, through streaming emission or as a result of a defined variation triggering (which will be evaluated onto the Data owner Actor). Data will be accessed as Actor's resources, though its size can exceed Actor's capacity, handling it internally among several ones in a transparent way, so any of them can play as proxy to access the full Data.

* Each Target will have a Data linked to the quantification of its completion, called **Satisfaction**. Every Actor will handle an **ActorSatisfaction** as a Target average Satisfaction weighted by its Criteria evaluation. All Satisfactions are applicable to the quantification feedback.

* All resources (which are dynamic in number, capabilities and availability) will rely in sort of a **TOP Operative System** or **TOPOS** which will offer some primitives to handle resource location, communication, allocation/reservation, execution/target-ization, and so on, in several ways (topologies, architectural implementations) according to the number of available Actors and Capabilities (broadcasting when they are few, centralizing when they are enough, decentralizing when they are too many).

There's an ever-evolving diagram [here](https://docs.google.com/presentation/d/1QyeBs7_SLMdeNhPlgIB-OjN6DZkB-4JQEe9jMf5JI88/edit#slide=id.g4cecfa50d_00).