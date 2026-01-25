```plantuml
@startuml
actor Jim
actor Douwe
participant "Café" as Cafe
participant "Bar" as Bar


== Buiten ==
Jim -> Douwe: Fietsen naar Douwe
Jim -> Cafe: Samen doorfietsen naar café
Jim -> Cafe: Aankomen bij café
Jim -> Cafe: Wachten op bier


== in cafe ==
Jim -> Bar: Bier bestellen
Cafe -> Bar: Bier Tappen
Bar -> Jim: Bier ophalen
Jim -> Jim: Naar huis gaan
Douwe -> Douwe: Naar huis gaan

@enduml

```