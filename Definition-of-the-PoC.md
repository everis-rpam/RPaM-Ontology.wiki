_Disclaimer_

_The information and views set out in this publication are those of the_
_author(s) and do not necessarily reflect the official opinion of the_
_Commission. The Commission does not guarantee the accuracy of the data_
_included in this document. Neither the Commission nor any person acting_
_on the Commission's behalf may be held responsible for the use which may_
_be made of the information contained therein._

_© European Union, 2019_

-------------------------------------------

# TABLE OF CONTENTS

[1\. Context](#Context)

[2\. Objectives](#Objectives)

[3\. Governance Structure](#Governance_Structure)

[4\. Use Case](#Objectives)

[5\. Requirements](#Requirements) 

[6\. Roadmap](#Roadmap) 

[6.1\. Overview](#Overview)

[6.2. Local Implementation](#Local_Implementation)

[6.2.1. XSD Generation](#XSD_Generation)

[6.2.2. Simulation pipeline](#Simulation_pipeline)

[6.3. Testbed Validation Service](#Testbed_Validation_Service)

[6.4. Documentation](#Documentation)

[7\. Additional considerations](#Additional_considerations)

-------------------------------------------

_authors: Jade Maana, Konstantin Ivanov,  & Michael Weaver  (everis)_
# Context

In order to instigate and facilitate the use of cross-border electronic
Representation Powers and Mandates, the European Commission (DIGIT, with
the support of DG CNECT) seeks to create a shared European data model
for Representation Powers and Mandates, through the ISA2 Programme
Action 2016.12 "Semantic Interoperability for Representation Powers and
Mandates".

Creating a common semantic framework within the European Union will
allow Powers and Mandates' data originating from the information systems
of one Member State (MS) to be automatically processed by the
information systems of any other MS.

During Phase 0 of this Action -- developed in a previous contract -- a
number of studies assessed the preparedness of MSs to initiate
cross-border interoperability of electronic Representation Powers and
Mandates.

A shortlist of five services were identified as priority business cases
for cross-border scenarios.

Each MS's AS-IS situation was analysed and evaluated across the
Interoperability Framework's layers. Information requirements were
identified and from these, ten feasible solutions were listed and ranked
by feasibility criteria.

Finally, a set of twelve recommendations were issued as next steps
towards cross-border and cross-sector interoperability for eMandates.
All these results were published in Joinup and summarized in an
Executive Summary (see document Executive summary -- Semantic
interoperability for Representation Powers), and were then taken into
account as a basis for the development of the next phase in the
following contract.

In **Phase 1 of the Action**, four main tasks were entailed.

The first task consisted of analysing and comparing existing electronic
Mandate systems and data models in six selected pioneer MSs, namely
Austria, Belgium, Finland, The Netherlands, Portugal, and Spain.

This desk research aimed to determine:

-   which types of Mandates were used,

-   how the Mandates were defined, collected, and used to grant access
    to the public service applications,

-   what types of representations were supported,

-   if there were commonalities and differences between MSs regarding
    both the semantic and legal dimensions,

-   and the needs for MSs to facilitate the federation of their
    information sources, considering all the interoperability layers.

A detailed report was delivered with the specificities of each system
(see document RPaM-State-of-affairs of EU eMandate Systems).

The most relevant commonalities found between the MSs were that:

-   most MSs had developed or were willing to develop a centralised
    system that would be connected to the national eID scheme,

-   this centralised system would be available for all public service
    applications,

-   and that the process would be fully digital.

On the other side, the most relevant difference was that the MSs are using different types
of data storage solutions.

Some MSs are using a generic eMandate register, others use the existing
base registries for citizens and companies, and yet others use the
eMandate system manager or the public service application local
databases.

Regarding cross-border scenarios, practically none of the MSs had worked
on the cross-border usage of eMandates due to the inherent complexities
-- except pilot projects between Finland and Estonia, and between the
Netherlands and Belgium; other than UMM&DS, no common/harmonised
cross-border vocabulary or data model is currently used between MSs;
very few common/harmonised vocabularies exist at the national level, for
one-sector or cross-sector interoperability scenarios (Spain, Finland).

The insights and findings of this research led to the development of a
second task where a solution to the main challenges of cross-border
interoperability was defined (see document RPaM-Use cases and
architecture). The need for a defined EU Powers taxonomy was identified
and solved.

Six different Use Cases were also depicted to draw situations where a
system could be accessed across borders. Still, only two Use Cases
entailed the real exchange of information between systems in different
Member States:

-   Use Case 0 -- Cross border user eAuthorisation, where a natural
    person wants a service used on his/her behalf in another EU MS.

-   Use Case 1 -- Cross-border Mandatee eAuthorisation, where a natural
    person in MS-A, acting on behalf of another natural or legal person,
    wants to access a service in MS-B.

Various existing architecture solutions (e.g. STORK 2, TOOP, eIDAS) were
analysed and compared, arriving at the final recommendation of reusing
and extending the eIDAS infrastructure. In addition, an agreement is
required to define whether the recognition of the eMandate (i.e.
authorisation criteria and evaluation of eMandate validity) should
happen in the Service Provider (aka data-oriented recognition) or if it
should rely on the cross-border eMandate system on the basis of commonly
agreed criteria (aka trust-oriented recognition). As a result of the
analysis and discussions, a proposal of hybrid federation, i.e. a
combination of a trust-oriented plus data-oriented architectural
approach, has been put forward.

Lastly, a draft proposal for both a common vocabulary and data model for
cross-border Representation Powers and Mandates was built, based on the
reuse of existing vocabularies for the modelling of a flexible and
expressive European Core eMandate Vocabulary. Based on the
recommendations given, the report concludes with the challenges faced in
each of the interoperability layers (legal, organisational, semantic,
technical, and governance).

**The third task of Phase 1** was the detailed description of the
cross-border scenarios identified as part of Use Cases 0 and 1 (see
document RPaM\_Description of cross-border scenarios for eMandates).

The report provides visualizations with drawings and examples of the
different situations where cross-border interoperability takes place,
such as:

> *"You are a French citizen, on holidays in Italy. You are sick and
> have been admitted to* *a hospital. You mandate your friend, who is an
> Italian citizen, using the Italian eMandate System so that he can act
> in your name as you think he would make better decisions regarding
> your health* *in the current circumstances."*

Finally, the **fourth and** **final** **task of Phase 1** of the Action
aimed to share all findings gathered with Member States participants in
order to create a confirmed common data model and architectural
approach. To do this, discussions were held with a Working Group over
four webinars from in January and April 2019. Feedback and improvement
proposals were taken into account as data model refinements.

The final outcome of this project (analysis, specifications, development
artefacts, Working Group meetings products and references) are publicly
available at <https://github.com/everisrpam/RPaM-Ontology>.

At the time of writing this document, the **second phase** of the
project had been initiated. It consists of a **Proof of Concept** aiming
to ensure that the common data model developed during the previous phase
complies with the information requirements of the Member States. In
order to accomplish this goal, a sample group of Member States will
cooperate with the RPaM technical team to ensure that the RPaM Ontology
supports each of these Member States data models.

# Objectives

The objective of this document is to define the scope of the RPaM Proof
of Concept. Based on the results of the previous RPaM phases, this
document aims to depict and drive the Proof of Concept execution.

The diagram below depicts the Proof of Concept and the RPaM Artefacts
that it uses.
![](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Definition%20of%20the%20PoC/Knowledge%20Map.png)

After providing an overview of the project, this document describes the
use cases and scenarios that the RPaM Ontology must support. Based on
the studies elaborated upon during the previous phases of the project,
the business requirements and technical requirements that the RPaM
Ontology must comply with are extracted and documented within this
document.

While some of the requirements were communicated through the
aforementioned Working Group Meetings, most of the requirements were
confirmed from the use cases and business processes depicted during the
analysis phase.

# Governance Structure

The RPaM governance structure has been defined within the [Governance
and Change Management
Policy](https://github.com/everis-rpam/RPaM-Ontology/wiki) as the
persons or group of persons responsible for the coordination, review,
and endorsement of every new update of the ontology.

The objective of the ontology is to verify that the RPaM Ontology is
compliant with the needs of the Member States, and to update the
Ontology when needed. Due to this fact, the execution of the Proof of
Concept must conform to the defined RPaM governance and change
management policy.

Selection of Participants for the Proof of Concept
==================================================

This section lists the participants in the Proof of Concept. While the
different Member States are used to verify the cross-border
interoperability of the ontology:
- Austria
- Finland
The involvement of TAXUD aims todemonstrate that the ontology is also applicable in a specific business
domain.

Use Case
========

As agreed upon, among the governance structures of the RPAM project,
this Proof of Concept will ensure that the RPaM Ontology complies with
Use Case 1, **Cross-border Mandatee eAuthorisation** (see Use Cases and
Scenarios document).

This use case consists of a natural person in a Member State acting on
behalf of another natural or legal person, accessing a service that is
in another Member State.
![](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Definition%20of%20the%20PoC/Use%20Case.png )

In order to authorise the user to access the desired service, two
conditions must be met.

1.  First, the system must be able to determine the identity of the user
    regardless of the member state who issued his proof of identity. As
    stated above, the EU Electronic Identification and Trust Services
    (eIDAS) Regulation mandates that all public digital services in an
    EU member state must accept electronic identification from all other
    EU member states.

2.  Second, the digital public service must verify that the identified
    user has the power to access the service.

In this use case, the user will systematically be a Mandatee. Stated
differently, the user will be acting on behalf of a person who has the
power to access the digital public service. Thus, in order to authorise
an identified user, the system must request the mandate from the Member
State where this user has been empowered.

The RPaM ontology includes: the exchange documents that will allow these
transactions, eMandate request, and eMandate response.

Requirements
============

This section lists the business and technical requirements that the
Ontology must conform with:

*   **RP-REQ-01:**   The datasets must be expressed in XML format.               
*   **RP-REQ-02:**   The ontology must be expressed using an XSD schema.                
*   **RP-REQ-03:**   The conformance of the data with the RPaM Business Rules must be tested using Schematron.           
*   **RP-REQ-04:**   The validation system provided to the member states during the pilot must be deployed in the ISA2 Interoperability Testbed.
*   **RP-REQ-05:**   The validation system must allow the validation of the RPaM exchange documents validated in the local implementation.             
*   **RP-REQ-06:**   A Service Provider must be able to indicate which information is expect from the mandate registry.
*   **RP-REQ-07:**   A Mandate Registry must be able to compare the mandate request information with information expressed in national format.
*   **RP-REQ-08:**   A Service Provider must be able to send an RPaM Conformant Request.
*   **RP-REQ-09:**   The Mandate Registry must be able to identify the eMandate Request Issuer.
                  
Other requirements referred to as "information requirements" are
implicitly provided by the ontology.

-   **Glossary:** The result of the analysis phase and the mapping of
    the ontology with the Member states data models. As the
    terminologies and definitions in the glossary might be reviewed, the
    glossary is not definitive.

-   **The entities, the data properties** (class attributes) **and
    object properties** (relation properties).

-   **Reference data:** Taxonomies, code-lists and other types of
    controlled vocabularies.

Roadmap
=======

This section describes the set of steps needed to execute a successful
RPaM Ontology proof of concept. The roadmap aims to verify the
conformance of the RPaM Ontology artefacts with the Member States
Information Requirements.

These artefacts are therefore an input for the Proof of Concept roadmap:

-   **RPaM Ontology:** The set of concepts and categories representing
    the powers and mandates, their properties, and the relations between
    them.

-   **Powers Taxonomy:** The scheme used for the classification of
    powers.

-   **Business Rules:** Data Model constraints stemming from business
    requirements.

As a first step, the proof of concept will be deployed locally, once all
the necessary artefacts are ready to be deployed online for the Member
States. Validation artefacts will be deployed in the interoperability
TestBed.

![](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Definition%20of%20the%20PoC/RPaM%20Roadmap%20Overview.png)

As depicted in the diagram above, this project consists of three main
phases. The table below provides the timeline for completing each phase.

![](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Definition%20of%20the%20PoC/Planpng.png)

The sections below discuss each of these phases.
                                                                                              
Overview
------------------------

The RPaM Local Proof of Concept consists in solutions aiming to
demonstrate the feasibility of the RPaM cross-border e-authorisation use
case. The two solutions developed in the context of this PoC are:

1.  **Local Implementation** (Section 2): Software solution aiming to
    demonstrate that the RPaM exchange documents defined in the RPaM
    Ontology are conformance with the Member States Information
    Requirements and the cross-border e-authentication processes
    requirements.

2.  **Validation Service** (Section 3): Validation solution provided to
    the Member States for verifying that their exchange documents are
    compliant with the RPaM Ontology.

![](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Definition%20of%20the%20PoC/RPaM%20cross-border%20png.png)

The table below lists all the steps depicted in the figure above, that
are necessary for the simulation of the RPaM e-authorisation use case.

*   **Step 0:**   In an RPaM cross-border authentication scenario, the eMandate is generated by a Service Provider when a Citizen or Business wants to access a digital public service on behalf of another person.
*   **Step 1:**   The generated mandate file is used by the Service Provider to create an eMandate Request to the Mandate Registry.
*   **Step 2:**   The Mandate Registry uses the Mandate contained in the Request and, if necessary, transforms it into the format used at the national level.
*   **Step 3:**   The mandate Registry verifies that the Mandate exists and checks the status of the powers before answering the Service Provider.
*   **Step 4:**   The eMandate Registry prepares an RPaM eMandate Response for the service provider. Depending on the verification in step 3, the eMandate Registry contains an exception or not.

Local Implementation
--------------------

This section describes in detail the scope of the PoC local
implementation.

### XSD Generation

The first step for local implementation is to generate the RPaM XSD
Schema from the RPaM Ontology. It will happen over two stages, the first
being the manual mapping of the ontology to an OpenOffice spreadsheet
(ODS) file provided by the OASIS committee. Accordingly, the final
artefacts will be based on the UBL International Standard ISO/IEC 19845.
Next, the ODS file will be used in combination with XSLTs from UBL to
complete the transformation into the finished product of the RPaM XSDs.
The schema below illustrates the process of the transformations needed
to obtain the final artefacts.

![](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Definition%20of%20the%20PoC/UBL%20artefact%20generation.png)

### Simulation pipeline

Once the XSD is generated, a transformation and validation tool will be
developed. Its aim is to simulate the cross-border e-authorisation use
case depicted in the figure above.

Given that the input for the simulation tool is a mandate dataset in XML
format -- the preferred format of the Member States -- the simulation
tool will use XML based open specifications from the extensible
Stylesheeets Languages Family (XSL) for:

-   **Transformation** through the RPaM XSD Schema, of a Member State´s
    dataset to another Member State´s dataset.

-   **Validation of the output dataset** against the RPaM Business
    rules.

Additionally, for the local implementation, an automation tool will use
a data flow automatization tool.

The table below lists the main technologies used for the PoC Local
implementation.

![](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Definition%20of%20the%20PoC/Technologies.png)

Testbed Validation Service
--------------------------

Within the context of this project, the pilot should be understood as
the execution of the processes aimed at providing the Member State with
an online tool for validating their datasets. For this purpose, the
validation artefacts developed in the local development environment are
loaded and configured for the **ISA² Interoperability Test Bed**.

The main objective is to allow the EU Member states to verify the RPaM
Conformance of their datasets using an online platform, and therefore, guarantee that their data conforms with the defined European common
model.

More specifically, the Interoperability Test Bed service that will be
available to the Member States is the TestBed XML Validator. It will
allow a service provider to validate the conformance of an eMandate
Request, or an eMandate Response with the RPaM Ontology, and therefore,
guarantee the exchange of information for a cross-border authentication.

Documentation
-------------

The last activity of the Proof of Concept is the update of the RPaM
Ontology technical specification, according to the changes in the RPaM
XSD Schema stemming from the proof of concept execution. The result is
an RPaM Ontology that conforms with the data provided by the Member
States. Once the technical specification has been updated, all the
publicly available documentation will be amended accordingly.

To allow autonomous use of the validation solution provided within the
interoperability Testbed, a **user manual** will be produced and shared
with the PoC Participants. Additionally, the Member State should be able
to develop an RPaM validation solution tailored for their information
requirements. For this purpose, **guidelines** on how to develop the
necessary artefacts and deploy them using the Interoperability Testbed
will be published by the RPaM technical team.

Finally, the present document "Definition of the PoC" will be updated if
deemed necessary, and a **webinar** where the work performed and the new
version of the RPaM Ontology will be presented will be given.

Additional considerations
=========================

The data sent by the different participants to the proof of concept is
diverse and therefore will be used in a different manner for the
execution of the Proof of concept. For instance, the catalogue of
services sent by the Netherlands will be used exclusively for enriching
the powers taxonomy. For this purpose, the details of how the artefacts
have been used, and the impact of the lack of completeness of the data
provided, will be explained within the final report of the proof of
concept.

Additionally, in some cases the data provided by the Member States is
unstructured, expressed in the native language of the MS, or incomplete.
This is mainly because the Member States are reluctant to share "real
data". In these cases, depending on the volume of data, the data will be
translated and structured as much as possible.

Finally, legal barriers to the success of the proof of concept are
foreseen. For instance, the non-harmonisation of the services proposed
by the different Member States is anticipated to hamper cross-border
interoperability. The final reports of the proof of concept will
elaborate on the barriers discovered and propose solutions.

