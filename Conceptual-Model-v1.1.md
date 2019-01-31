== Conceptual Model Diagrams

* link:#RPaM-Ontology-[RPaM Ontology]
* eMandate Request
* eMandate Response
* ePower Request
* ePower Response
* CPSV AP RPaM
* link:#CCEV-[CCEV]

The figure below provides a general view of the Classes and relations of the RPaM Ontology.    

The conceptual data model is available both as a link:https://github.com/everis-rpam/Core-Vocabulary/blob/master/02-Vocabularies/RPaM/RPaM_Ontology.xml[XMI format] and link:https://github.com/everis-rpam/Core-Vocabulary/blob/master/02-Vocabularies/RPaM/RPaM.EAP[Enterprise Architect] project file. 

The subsections below provide further details on key Classes of the ePO and about how these Classes relate to other Ontologies. Furthermore, a brief description for each model is provided in order to make it more understandable.

.Legend
image::https://github.com/everis-rpam/Core-Vocabulary/blob/master/02-Vocabularies/RPaM/img/Legend.PNG[Legend, align="center"]

* Boxes in colour beige are Classes, i.e. main entities of the ontology, like "Mandator", "Mandatee", "Power", etc.;

* Boxes in colour green are "Code Lists", i.e. enumerations of disjoint concepts represented with a code);

** Classes may contain codes. In this representation, the RPaM codes are not included inside the Class but are represented as associations of the Class to a specific enumeration element.

* Classes associate other classes via "object properties", i.e. directed association arrows ("predicates", from the ontology perspective) that have a class at the origin (the subject of a triple, in the ontology) and another class at the end of the link.

* "Data properties", i.e. links between the Class and more primitive/basic elements, are represented as attributes of the Classes, e.g. Text, Indicator, Date, etc.;

* Associations between Classes are represented as unidirectional arrows to keep the diagrams simple. However, when the association is bi-directional it is indicated with two predicates and the second one is enclosed with parenthesis "()". In the OWL-TTL these are declared as "inverse" properties.


== RPaM Ontology link:#conceptual-model-diagrams[↑]


General view of the Classes and relations of the RPaM v1.0.0 Ontology.

.RPaM v.1.0.0 - Conceptual Data Model, overview
image::https://github.com/everis-rpam/Core-Vocabulary/blob/master/02-Vocabularies/RPaM/img/RPaM_Ontology.png[RPaM-Ontology, align="center"]

== eDocuments 

=== eMandate Request link:#conceptual-model-diagrams[↑]

.eMandate Request

_**Ongoing**_

=== eMandate Response link:#conceptual-model-diagrams[↑]

.eMandate Response

_**Ongoing**_

=== ePower Request link:#conceptual-model-diagrams[↑]

.ePower Request

_**Ongoing**_

=== ePower Response link:#conceptual-model-diagrams[↑]

.eMandate Response

_**Ongoing**_

=== CPSV-AP RPaM link:#conceptual-model-diagrams[↑]

.Core Public Service Vocabulary Application Profile RPaM

_**Ongoing**_

=== Criterion link:#conceptual-model-diagrams[↑]

.Core Criterion Evidence Vocabulary
image::https://github.com/everis-rpam/Core-Vocabulary/blob/master/02-Vocabularies/RPaM/img/Criterion.png[Core Criterion Evidence Vocabulary, align="center"]