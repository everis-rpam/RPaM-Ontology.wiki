= *Representation Powers and Mandates (RPaM)*

= _Ontology Development Report_

== Abstract
In 2018 The Directorate-General for Informatics (https://ec.europa.eu/info/departments/informatics_en[DG-DIGIT])
of the European Commission started a project funded by the https://ec.europa.eu/isa2/home_en[ISA Programme]
to organise and support the development of an ontology about the Representation of Powers and Mandates,
from now on the RPaM Ontology.

The ultimate objective of the Representation Powers and Mandates (RPaM) Ontology is to put forth a commonly agreed vocabulary
that will conceptualise, formally encode and make available in an open, structured and machine-readable format data about the
representation of powers and mandates, covering it from end to end. It is the intention of the vocabulary to unify existing
practices, thus facilitating seamless exchange, access and reuse of data.

In the framework of this project, we will identify and give examples of each step of the process and phases for creating
the Core Vocabulary of Powers and Mandates.

In parallel to this process, a working group composed of stakeholders from multiple interested groups was set up.
This working group helped deciding by consensus on how the vocabulary should be developed at all stages and also helped
deciding how to adopt the first draft of the specification proposed and described during the first meeting. This project
provided the working group with the process, methodology and technology carried out for developing the final version of
the Core Vocabulary of Powers and Mandates.

This document describes the objectives, the methodological approach and the deliverables produced in this project.

== I. Context

=== RPaM objectives

- Identify the key elements for describing a representation relationship that allows a service provider to assess the scope of
online transactions that the representing person is allowed to perform on behalf of the represented one;

- Extend the ISA core vocabulary with the definition of cross-sector machine-readable descriptions of representation
powers and mandates, applicable in cross-border interactions, and aligned with existing core vocabularies
(person, legal entity, public organisation, public service, etc.);

- Create a generic technical specification, including a data model, for the definition of a container of representation
powers and mandates;

- Identify the main technical needs for the automatic federation of representation powers and mandates
sources of information existing in MSs;

- Design reusable solutions for (i) validating whether machine-readable descriptions of representation
powers and mandates comply with the defined specifications and (ii) Creating automatic mappings between the defined
specifications and the data models used in MSs at national level for describing representation powers and mandates,
allowing the harmonisation of the models.

=== Scope

The scope to create a shared European data model for RPaM consists of three scenarios:

1.	*Cross-border* scenario, which allows Powers and Mandates’ data originating from the information
systems of one Member State (MS) to be processed automatically by the information systems in another MS;

2.	*Cross-domain* scenario, which allows the use of the model independently from the domain where it is used,
e.g. between Health, Justice, Education, Procurement, Base Registries, etc.;

3.	*Cross-sector* scenario where the model intends to cover the needs of the Public Sector Administration and
Private Sector Business Domains, e.g. between Public Health Services and private Medical Service Providers,
pharmaceutical industry, research centers and academia, Intellectual Property Registers, etc.

==== In-scope

The Knowledge Map (K-Map) below provides an abstract representation of the objectives, tasks, inputs and outputs in the
scope of the RPaM Ontology.

image::https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/RPaM_Development.png[RPaM development: width="600" align="centre"]

Each task (ellipses in blue) is used to organise the structure of the rest of this document into four main sections:

-   *Business analysis and use case definition*:
-   *Information requirement elicitation*: About the main inputs taken into consideration when identifying information
requirement and artefacts used to this elicitation;
-   *Conceptual Data Model*: About the analysis of the information requirements - and business rules- and the drafting
of a simple graphic representation of the Ontology;
-   *OWL design and implementation*: About the transformation of the Conceptual Data Model into a machine-readable OWL
DL format that includes the vocabulary and the axioms of the ePO;
-   *SKOS-XL Taxonomy*: About the design and implementation of the Taxonomy Of Powers.

==== Out-scope

The following activities are out of the scope of this project:

-   *Software development*: no software or application is developed in this first phase of the project. Only the domain of RPaM is modelled;
-   *Semantic interoperability*: about the semantic validation in the actual eBusiness domain transactions;
-   No *proof of concept* or *pilot* has been developed either. These two activities will be carried out in the next RPaM contract.
For further information see link:[Next steps] section.

=== Methodological approach

To reach the strategic objectives stated above this version of the RPaM is based on a few global principles:

1.  *Business and Information requirements cannot contradict the EU and the Member States legislation*:
-   The RPaM Ontology and the criteria are mainly based on the EU Directives, the RPaM glossary, the General Data Portection Regulation (GDPR),
the Regulation on electronic identification and trust services for electronic transactions in the internal market (eIDAS),
and other EU legal framework related to the scope of the project.
2.  *Information Requirements should be identified through the analysis of the business processes*;
3.  *Use Cases around the policy area should be defined to (i) complement the identification of information
requirements; and (ii) test the completeness, correctness and performance of the Ontology*:
-   Use Cases defined in this project will be essential instruments to complete and test the information requirements elicited
during the analysis of the business area. The aim of these cases is to provide the largest part of the requirements necessary to
implement and test the conceptual model and the OWL-TTL generation which is the object of RPaM.
4.  *Reuse of ontologies*:
-   There is no point in reinventing models that already exist and are reusable. That is the case, for example, when representing
entities such as natural persons, legal persons, addresses, etc. Hence, for generic ontologies, we proposed to reuse:
ISA2’s CCEV (https://joinup.ec.europa.eu/solution/core-criterion-and-core-evidence-vocabulary[Core Criterion and Evidence Vocabulary]),
W3C’s (https://www.w3.org/TR/vocab-org/[Organization Ontology]), SKOS (https://www.w3.org/TR/2008/WD-skos-reference-20080829/skos.html[Simple Knowledge Organization System]),
and FOAF (http://xmlns.com/foaf/spec/[Friend of a Friend]).
-   Other lexical (non-ontological) resources and good practices have been taken as models to inspire the drafting of subvocabularies
to be imported and reused by the RPaM Ontology. This has been the case of the CCTS (https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/03-Syntax_Bindings/OWL-DL-TTL/ccts/ccts.ttl)[Core Component Type Specification] Identifier, Amount,
Quantity and Measure); and http://docs.oasis-open.org/ubl/UBL-2.2.html[UBL-2.2] (OASIS https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/03-Syntax_Bindings/OWL-DL-TTL/ubl/ubl.ttl[Universal Business Language]).
5.  *The Ontology must always be tested and perfected using a sufficiently large sample of real data*:
-   The analysis and design of an Ontology cannot be declared as finished unless it is tested. The Use Cases are only one
of the essential elements to reach this goal. However the testing cannot be trusted unless the data used are not (i) abundant,
(ii) real data, and (iii) with a certain degree of quality. In the case of RPaM, a fake dataset was created to be able to check
the consistency and coherence of the model. Although the results have been as expected, the fact of having created a dataset
with non-real data means that the analysis and design undertaken so far, cannot be considered definitive.

=== RPaM governance

The goals of the governance and maintenance structure are to coordinate, review and endorse every new update of the ontology.
The figure below provides an overview of the distinct persons or groups of persons which are in charge of executing these steps.

image::https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Governance.png[RPaM Governance: width="600" align="centre"]

The following table shows the different roles and responsibilities regarding RPaM Governance:

.Governance roles
|===
|Who |What |When

|The steering committee
|The Steering Committee (SC) helps connect RPAM to other on-going related efforts, projects and initiatives thus ensuring that the development aligns with these other groups and takes advantage of new opportunities.
|Continously

|The project officer
|The RPAM Project Officer (PO) conducts, assists, coordinates, etc., - with the help of the technical team - the development of the project.
|Continously

|The technical team
|The main role of the Technical Team (TT) (presently composed of contractors) is to carry out the operational work, implement and maintain the RPAM. In this respect, the TT is expected to provide the PO with input and advice concerning the design of the ontology.
|During the development

|The RPAM Stakeholders
|The RPAM Stakeholders are the primary source of feedback on the ontology. This multi-stakeholders group encompasses Member States, European Institutions, private sector organisations or any third party interested in the development of the ontology.

Both the PO and the TT shall provide communication means and ensure that the RPAM Stakeholders ideas are taken into consideration
|Continously
|===

For more details on the members of each governance body see the GitHub article link:https://github.com/everis-rpam/RPaM-Ontology/wiki/RPAM-Governance-Framework-and-Change-Management-Policy-(Work-in-progress)[RPaM Governance Framework and Change Management Policy].

== II. Information Requirements

This section covers the process applied for the elicitation of information requirements.

The output of this task are mainly two artefacts:

1.  The RPaM Glossary, containing the definitions of the RPaM concepts used along the project;

2.  The Information requirements identified during the analysis of the scope of the project and during the development
of the Conceptual Data Model.

=== RPaM Glossary

The concepts of the glossary have been detected through the business analysis of RPaM and through the design of the CM.
This glossary will be available both in a spread-sheet and in a HTML format.

The Glossary objectives are the following:

-   To help analysts design the Ontology. Its input is the "Conceptual Data Model", however, adds more details such as
related terms, requirements, etc.

-   To maintain the definitions of the data elements. The RPaM Glossary contains mainly the definitions of the concepts
used in the Ontology.

=== Current status of the Glossary

The RPaM Glossary is currently under revision by the technical team and the stakeholders. This revision makes evident
how the Conceptual Data Model is being continuously improved.

== III. Conceptual Data Model (CM)

In the Conceptual Data Model up to six diagrams have been designed. Three of them cover specific RPaM "topics" such as Mandate,
Mandate Request and Mandate Response. There is also an Agent diagram which represents the relations among the different actors
of the Representation Powers and Mandates scope. Two additional diagrams about Criterion and Data Types are provided in the
same conceptual model file.

This section covers the development of the Conceptual Data Model.
The model is available both as an http://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/02-Conceptual_Data_Model/RPaM_v0.2.0.xml[XMI format]
and https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/02-Conceptual_Data_Model/RPaM.EAP[Enterprise Architect] project file.

=== How to read the diagrams

The following sections provide further details on the key diagrams and classes of RPaM and how these classes are related
to other existing ontologies. A brief description for each model is provided in order to make it more understandable.

The "legend" shows how to read and represent the different components of the diagrams.

image::https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/02-Conceptual_Data_Model/img/Legend.PNG[Legend: width="600" align="centre"]

•	Boxes in colour beige are Classes, i.e. main entities of the ontology, like "Mandate”, "Mandator", "Mandatee", “Power” etc.;
•	Classes may contain codes. In this representation, the RPaM codes are not included inside the Class
but are represented as associations of the Class to a specific enumeration element.
•	Boxes in colour green are "Code Lists", i.e. enumerations of disjoint concepts represented with a code);
•	Classes associate other classes via "object properties", i.e. directed association arrows ("predicates",
from the ontology perspective) that have a class at the origin (the subject of a triple, in the ontology) and another class
at the end of the link (the "object" of the triple).
•	"Data properties", i.e. links between the Class and more primitive/basic elements, are represented as attributes of the Classes.
•	These attributes appear as lines of text inside the box representing the Class, e.g. see the attributes
"Description: Text [0..n]", "ID: ccts:Identifier [1..*]" and "Name: Text [0..*]", inside the Class "Power".
•	Associations between Classes are represented as unidirectional arrows to keep the diagrams simple.
However, there could be bi-directional associations which in the OWL-TTL are declared as "inverse" properties. Examples:
- "A Mandator has on or more powers", and
- "A power is the Power of a Mandator”;

=== Mandate

The following diagram defines the class Mandate and its relations with the other classes of the data model.

According to the RPaM Glossary, a Mandate is .............

image::https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/02-Conceptual_Data_Model/img/Mandate.png[Mandate: width="600" align="centre"]

1.  The Mandate is a type of Evidence. That's the reason why a Mandate inherits from Evidence, a Mandate is a record, and a record is an evidence.
2.	A Mandate has only one Mandator;
3.	The Mandator is a specialisation of an Agent. This Agent can act as an intermediary of another Mandator through
the property “proxy”;
4.	The Mandator draws the Power from different sources;
5.	Both the Power of the Mandatory and the Power of the Mandate may need to be specified through one of these sources.
So we have identified up to 4 different types of possible sources:
-	A Mandate: the source of one Power can be another Mandate. This is the case of delegations, which is kind of a chain
of empowerments;
-	Legislation (legal basis): which corresponds to the ccev:Legislation class;
-	Regulated professions: the source of the Power can be a regulated profession like a judge, etc. This was identified by SEMPER;
-	Specific roles: for instance civil servants that play a role in a public administration.
6.	The Power has powers. These powers are being granted to de Mandatee, and it is through the Power that the Mandate
and the Mandator are linked to the Mandatee;
7.	The Power needs to be categorised in terms of actions, events, and objects. This is the taxonomy of Powers
“rpam:EUPowerTaxonomy”, that is linked to the Power class;
8.	The Powers can be constrained/restricted. This means that the use of the Power can be limited through specific
properties for both the Mandator and the Mandatee. These properties are “mandatorConstraint” and “mandateeConstraint”;
9.	Power constraints are represented through the properties of CCEV (Core Criterion and Evidence vocabulary).
It is a very generic vocabulary and allows to define any types of constraints. For instance: period of validity of the Power,
financial thresholds, whether the Power are single-use or multiple-use, etc;
10.	The class ubl:Period corresponds to the registration of the life of the Mandate. The Mandate has a start date,
and once it is struck-off the registry, the Mandate is finished.
11. Co-Representative*

=== Mandate Request

The following diagram shows the relations among the Mandate Request and the other classes of the data model.

According to the RPaM Glossary, a Mandate Request is an eBusiness Document that .............

image::https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/02-Conceptual_Data_Model/img/eMandateRequest.png[Mandate Request: width="600" align="centre"]

1.	The Mandate Request is an eBusiness Document that contains the expected information from the Service Provider
and it is used to request one or more mandates;
2.	The issuer of the document is a System, which is an specialisation of Agent (see the Agent diagram for further information);
3.	In the Mandate Request it may be additional documentation related/attached such as other types of evidences, certificates, etc..
This is represented in the class ubl:DocumentReference;
4.	The class ccev:Criterion allows to add extra information requirements and constraints.
Thus, a service with specific requirements and constraints can ask for these additional information.

=== Mandate Response

The following diagram defines the Mandate Response and show the relations with the other classes of the data model.

According to the RPaM Glossary, a Mandate Request is an eBusiness Document that .............

image::https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/02-Conceptual_Data_Model/img/eMandateResponse.png[Mandate Response: width="600" align="centre"]

1.	The Mandate Response is an eBusiness document that contains all the information that can be required by the Service Provider
to trigger the authorisation and it indicates who is the provider and the issuer of the Mandate;
2.	The Mandate Response may report exceptions;
3.	Similarly to the Request, the Mandate Response may contain additional documents.

=== Agent

In the Agent diagram, ontologies such as Foaf, org:Organization, UBL Ontology, etc. are reused. In the context of RPaM there
is the need to extend these ontologies by defining other attributes that are not in these ontologies.

The following diagram defines and represents all relations among the different classes of the ontologies mentioned above.

image::https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/02-Conceptual_Data_Model/img/Agent.png[Agent: width="600" align="centre"]

1.	The Mandator and the Mandatee are specialisations of Agent, meaning that both the Mandator and the Mandatee may be
Natural Persons, Legal Persons or Systems;
2.	In order to properly identify the Natural Persons, there is the need to indicate the information about the mother and the father
of that person through the properties “mother” and “father”;
3.	Systems may be representatives of natural and legal persons;
4.	The System has an endpoint which is a way of identifying what the system is, to whom belongs, etc.;
5.	The classes like ubl:Contact, ubl:PostalAddress, org:Site, etc., are used when there is the need of getting in touch
with any of the agents.
6.  ...

=== Criterion

This vocabulary was originally proposed in the context of the http://github.com/ESPD[ESPD Service and Exchange Data Model]
and e-Certis developments (under the mandate of https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex%3A32014L0024[Directive 2014/24/EU],
Articles 59 and 61, and the ESPD Regulation). OASIS http://docs.oasis-open.org/ubl/UBL-2.2.html[UBL-2.2] took also the CCEV
as the basis to model their documents Qualification Application Request and Qualification Application Response
(implemented as W3C XSD schemas).

During the analysis of the RPaM some aspects of this vocabulary were improved. The results of this improvement is presented
in the diagram below. Please compare this diagram with the https://joinup.ec.europa.eu/solution/core-criterion-and-core-evidence-vocabulary/releases[ISA2 vocabulary]
and the https://www.oasis-open.org/committees/document.php?document_id=60554[OASIS UBL-2.2] model.

image::https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/02-Conceptual_Data_Model/img/Criterion.png[Criterion: width="600" align="centre"]

=== CPSV-AP-RPaM

image::https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/02-Conceptual_Data_Model/img/CPSV-AP-RPaM.png[CPSV-AP-RPaM: width="600" align="centre"]

...

=== Data types

The Conceptual Data Model (CM) represents "data properties" (as understood from the ontology perspective) as "class attributes"
(as normally represented in UML diagrams). For the representation of literals and other attributes, the CM uses the CCT notation
(Text, Numeric, Indicator, Amount, etc.).

Beware, however that this ontology works with two types of data properties, those that can be considered truly "primitive"
(like Text, Numeric, Indicator, Date) and those that have additional dimensions (attributes) like Identifier, Amount, Quantity,
Measure and Code).

This RPaM implementation defines "primitive" the ones as xsd types: string for Text, dateTime for Date and Time,
 boolean for Indicator, decimal for Numeric, and so on. The rest of complex data types are implemented as classes
 with their own data properties, including a placeholder for the value (the actual datum).

image::https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/02-Conceptual_Data_Model/img/Data%20Types.png[Data Types: width="600" align="centre"]

== IV. Syntax Bindings

All deliverables produced during the development of the project, e.g. Glossary, the Conceptual Data Model, etc., were taken
into account to produce an OWL ontology.

The outcome of this task are mainly the expression of the ontology (link:https://en.wikipedia.org/wiki/Tbox[T-Box]) as an OWL-DL Turtle
syntax. The tool link:https://protege.stanford.edu/products.php[Protégé 5.2] has been used for the development of the T-Box.

This section describes the tasks performed during the development of the syntax bindings (see process "Syntax bindings"
highlighted in blue in the Knowledge Map below; inputs: "Conceptual Data Model", "OWL-Turtle syntax, RPaM Taxonomy").

image::https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Syntax_bindings.png[Syntax bindings: width="600" align="centre"]

=== RDF - oriented design and implementation

The development of the ontology has been expressed with the more expressive language link:https://ca.wikipedia.org/wiki/OWL[OWL-DL] (Description Logic), which allows for
advanced reasoning and logic inference, and the link:https://en.wikipedia.org/wiki/Turtle_(syntax)[Turtle] (TTL) syntax,
as it is more human-readable than the OWL-XML equivalent.

As commented above, for the drafting of the TTL syntax the RPaM development team used the Standford’s Protégé 5.2 editor.
The resulting OWL-TTL file can be accessed from the link:https://github.com/everis-rpam/RPaM-Ontology/wiki[GitHub Wiki]
page or from the link:https://github.com/everis-rpam/RPaM-Ontology/tree/v1.1.0/03-Syntax_Bindings/OWL-DL-TTL[repository].

The following picture is the representation of the OWL-DL file in Protégé.

image::https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/RPaM_Ontology.png[Protégé 5.2 for the edition of RPaM: width="600" align="centre"]

=== XML - oriented design and implementation

In the next phase of the project an XML version based on link:https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=ubl[UBL]
will be performed. See link:[Next steps] for more information.

=== Codes and Identifiers

A code is a shortened way (a number or a short abbreviated text), leading to the definition of a 'concept'. The code represents
the concept and is used by software applications to retrieve the definition of the concept or make automatic decisions.

An Identifier, in turn, can be understood as a value (represented as a short text, a number or a combination of both)
used to establish the identity of, and distinguish uniquely, one occurrence of an object following a pattern.

The essential distinctive features between identifiers and codes are:

1. Identifiers point at specific occurrences of objects (instances). Codes Replace concepts, eg. mandates identifiers.

2. Identifiers are virtually limitless while codes are finite. In other words, identifier lists are “open” (the lists may grow)
and code list are “quite closed” (they grow very slowly, once consolidated: new concepts appear rarely, and when an existing
code needs to be modified a new code is added and the old one is marked as "deprecated", i.e. not to be used anymore at some
point in time. Beware that "deprecation" doesn’t imply the elimination of the code from the code list, thus allowing for the
coexistence of the deprecated code with new code(s) that replace it.

Hence codes are maintained in 'Code Lists' whilst identifiers are usually kept in databases.

1. Identifiers are in principle maintained in the business domain, eg. mandates identifiers, mandators identifiers, etc.

==== Codes and code lists



=== Identifiers

The use of SKOS-XL in this project is because:

-   SKOS-XL enriches the model and the syntax bindings;

-   It allows taxonomies modelling. Not only designing a "flat" list of controlled terms;

-   It allows adding domain metadata and semantics when modelling the taxonomies;

-   It allows defining the different relations among the different elements of one taxonomy, as well as creating relations
among other existing taxonomies.

== V. Next steps

=== Proof of Concept & Pilots

The objective of the Proof of Concept is to validate the RPaM artefacts (Conceptual Data Model, Busniness Rules, constraints, etc.).
This validation phase will take place from May to December 2019, and it will consist of the following tasks:

1.  Task 1: Definition of a Proof of Concept (PoC);
2.  Task 2: Implementation of the PoC artefacts;
3.  Task 3: Implementation of the pilot;
4.  Task 4: Testing and documenting the PoC and the pilot.

The results expected for this phase of the project are:

-   The set of components deployed in the systems of pilot’s participants;
-   The RPaM artefacts updated during the PoC, if required;
-   The Technical Specifications of the RPaM artefacts;
-   The user manual for the installation of the components in production;
-   A conformance testing service within TestBed.