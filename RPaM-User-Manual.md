_**Disclaimer**_

_The information and views set out in this publication are those of the author and do not necessarily reflect the official opinion of the European Commission. The Commission does not guarantee the accuracy of the data included in this document. Neither the Commission nor any person acting on the Commission’s behalf may be held responsible for the use which may be made of the information contained therein._

_© European Union, 2019_
 
-------------------------------------------


Table Of Contents
========

[Introduction](#introduction)

[Context](#Context)

[Objective and Scope](#Objective-and-Scope)

[Local Implementation ](#local-implementation)

[Prerequisite Software ](#prerequisite-software)

[Adding the RPaM Processors ](#adding-the-rpam-processors)

[NiFi Boot up ](#nifi-boot-up)

[Importing RPaM Flow XML Template ](#importing-rpam-flow-xml-template)

[Basic Controls and Overview of NiFi Component Types
](#basic-controls-and-overview-of-nifi-component-types)

[NiFi Components ](#nifi-components)

[NiFi Flow Controls ](#nifi-flow-controls)

[Configuring the NiFi processors in the RPaM Flow](#configuring-the-nifi-processors-in-the-rpam-flow)

[Configuring the Service Provider Side](#configuring-the-service-provider-side)

[Configuring the Mandate Registry Side](#configuring-the-mandate-registry-side)

[Running the configured cluster ](#running-the-configured-cluster)

[Validation Service ](#validation-service)

[Annex A -- NiFi Components Specification](#annex-a-nifi-components-specification)

[Annex B -- Table of Abbreviations](#table-of-abbreviations)

[Annex C -- References](#references)

-------------------------------------------

_authors: Konstantin Ivanov, Jade Maana & Michael Weaver  (everis)_

Introduction 
============

The present document is dedicated to the participants of the
"Representation Powers and Mandates" Proof of Concept. It documents the
materials developed during the project and depicts the guidelines on how
to use them.

-   The proof of concept consists first in a local implementation aiming
    to verify that the RPaM exchange documents defined would allow a
    cross-border authentication between the participants.

-   Second, a validation service is provided to the Member States for
    verifying that their exchange documents are compliant with the proof
    of concept and therefore, suitable for the local implementation
    proof of concept.


Context
========

In order to facilitate the use of electronic Representation Powers and Mandates across borders, the European Commission (DIGIT, with the support of DG CNECT) has created a common European format for Representation Powers and Mandates, through the ISA2 Programme Action 2016.12 “Semantic Interoperability for Representation Powers and Mandates”.
For this purpose, the RPaM Ontology has been developed in collaboration with different EU Member States and public administrations interested in ensuring that the Ontology conforms with their information requirements. The final results of this first phase of the RPaM project (analysis, specifications, development artefacts, Working Group meetings products and references) of this section of the RPaM Action are publicly available at https://github.com/everisrpam/RPaM-Ontology.

The second phase of the project took place while the present user guide was elaborated on. This phase consisted of a Proof of Concept which aimed to ensure that the RPaM Ontology artefacts developed during the previous phase were sufficiently developed for implementation. This PoC was carried out with the collaboration and cooperation of four participants, namely, Austria, Finland, the Netherlands, and DG TAXUD.Objective and Scope

Objective and Scope
====================

The present document consists of a user manual for the participants of the “Representation Powers and Mandates” PoC. It documents the artefacts developed for developing and deploying the PoC systems and provides user guidelines.
The two solutions developed in the context of this PoC are:
1. **1.	Local Implementation (Section 2):** Software solution aiming to demonstrate that the RPaM exchange documents defined in the RPaM Ontology conform to the Member States Information Requirements, and the cross-border e-authentication processes requirements.
2.	Validation Service (Section 3): Validation solution provided to the Member States to verify that their exchange documents comply with the RPaM Ontology.
The current scope of these RPaM solutions is the RPaM Use case 1 – Cross-border e-authorisation described in the diagram below. For additional information consult the “Definition of the PoC”.

![RPaM cross-border e-authorisation use case](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/RPaM_Cross_Border_Use_Case.png)
Figure 1: RPaM cross-border e-authorisation use case

Local Implementation
====================

The RPaM Proof of Concept Local Implementation consists in the
simulation of the cross-border authentication interactions between a
Service Provider and a Mandate Registry.

Prerequisite Software 
---------------------

The User must have the following components before proceeding to the
configuration.

* [Java 11]( https://www.oracle.com/technetwork/java/javase/downloads/jdk11-downloads-5066655.html)

Note that the latest version of NiFi also supports Java 8, however, since Java 8 is no longer supported by Oracle, it is recommended that the user installs the latest JAVA 11 jdk.

* [Apache NiFi](https://nifi.apache.org/download.html)

Download the latest binary zip and decompress it on your machine.


Adding the RPaM Processors
--------------------------

Before booting up the application you have to add manually the two
processors provided for the installation:

-   **nifi-requestBuilder-nar-v2.nar**

-   **nifi-responseBuilder-nar-v2.nar**

To do this you have to copy the two files and paste them into the *"URL
to NiFi folder/lib"* directory.

NiFi Boot up
------------

The zip file already provides all the binary and jar files so there is
no manual installation, the user will only have to go to the **bin**
folder inside the main folder and run the **run-nifi.bat** bat file.
After some time the application can be accessed through a browser via
the provided URL:

-   <http://localhost:8080/nifi>

Note that it takes a few minutes for the application to appear in the
browser, also depending on the browser it may not automatically refresh
the page so it is recommended to manually do so every couple of minutes.
After some time the following screen should appear:

![NiFi User Interface](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/NiFi_User_Interface.png)
Figure 2: NiFi User Interface

Importing RPaM Flow XML Template
--------------------------------

On the left hand side of the browser window there will be two panels
named *Navigate* and *Operate*. If it is not so already, expand the
**Operate** panel and click on the upload template button as shown
below:

![Importing a template](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Importing_a_Template.png)
Figure 3: Importing A Template

You will be prompted to upload the RPaM-Nifi-Flow XML template provided
with the processors. After the upload is done the processor flow will
not appear directly and has to be added manually. To do so, on the top
left next to the NiFi logo can be seen all the component types that the
application provides. Drag and drop as shown the one named *Template* to
the center of the screen and window will appear with the template that
you just added.

![Inserting a Template 1](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Inserting_a_Template.png)
Figure 4: Inserting A Template 1

![Inserting a Template 2](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Inserting_a_Template_2.png)
Figure 5: Inserting A Template 2

After pressing add you should see the following processor flow in the
browser window.

![RPaM Flow](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/RPaM_Flow.png)
Figure 6: RPaM Flow

Basic Controls and Overview of NiFi Component Types
---------------------------------------------------

###  NiFi Components

Apache NiFi is a flow management system. It provides a useful way to
group and visualize many services into a single pipeline or multiple
clusters of pipelines. The core of NiFi is the processor. It's designed
to perform a single task/service inside the global pipeline and should
be independent from other components. Processors can have multiple
connections coming in or going out of them, and more can be added
depending on the processor, generally however there is an input
connection provided by another component and an output which carries the
processed information forward through the pipeline.

Information in NiFi is stored into a generic data record format called a
"FlowFile". NiFi encapsulates the information provided to it in
FlowFiles and also attaches relevant metadata information to them such
as file name, path, MIME type etc.

Besides the processors that do the information processing, NiFi provides
components for the grouping of multiple processors together in a single
cluster such as the processing groups and the remote processing groups.
It also provides input and output ports for communication between the
groups.

![Example of a NiFi processor with an input and output connection](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Example_of_NiFi_processor_imput_output.png)
Figure 7: Example of a NiFi processor with an input and output
connection

Note that for the purposes of the configuration we will use the **Name**
of the processor which is customizable when referencing one and not the
**Type**. Since there could be multiple of the same processor types in a
given flow, their names have been changed for an easier navigation. To
understand the difference between the **Name** and the **Type** of a
processor please have a look at **Figure 7**. A full list of all the
NiFi processors types used can be found at **Annex A -- NiFi Components
Specification.**

![RPaM Processor Diagram](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/RPaM_Processor_Diagramme.png)
Figure 8: RPaM Processor Diagram

![Example of a NiFi processing group](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/NiFi_Processor_Example.png)

Figure 9: Example of a NiFi processing group

### NiFi Flow Controls

Each processor or processing group can exists in multiple states. For
the purposes of this local implementation only four will be relevant.
They are displayed next to the processor with the following symbols:

![NiFi Processor States](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/NiFi_Processor_States.png)

Figure 10: NiFi Processor States

Each processor can be manually configured by right clicking on it and
choosing the desired state or multiple can be selected together and
configured through the *Operate* panel mentioned before on the right
side of the browser.

![Processor configuration](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/RPaM_Processor_Configuration.png)

Figure 11: Processor configuration

By default after the importation of the NiFi Template all processors
will be in either a Stopped or an Invalid state. If any are disabled
enable them now. If the processor is in an invalid state it has to be
configured which will be covered further down the guide. A global view
of the number and types of states of all the components inside the flow
can be found at the top middle of the browser:

![Global status bar](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Global_Status_Bar.png)
Figure 12: Global status bar

As mentioned before the processing groups are used to encapsulate
multiple processors together. The groups inside can be accessed by
double clicking on the group and the view will change to the one that is
inside that group. To move back you can click on the previous tab at the
bottom left of the browser window. Note that the last tab on the right
is the flow that you are currently viewing.


![Flow Views](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Flow_Views.png)

Figure 13: Flow views

Configuring the NiFi processors in the RPaM Flow
------------------------------------------------

This part of the document will go over how to configure all the
processors inside the flow. To demonstrate this we will take as an
example one of the member states specified in the flow, in this case
Austria. All of the partners have identical flows inside, the difference
is solely the values set inside the properties. In the initial window
double click on the processing group of Austria.


![Austria configuration](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Austria_Configuration.png)
Figure 14: Austria configuration

### Configuring the Service Provider Side

Inside it you will see the two main processing groups which simulate the
flow of information, as defined in the PoC document, the *Service
Provider* and the *Mandate Registry*.


![Configuring the provider side](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Configuring_Provider_Side.png)
Figure 15: Configuring the service provider side

Going further, inside the Service Provider side we have the following
pipeline.

![GetFile Processor](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/GetFile_Processor.png)
Figure 16: GetFile Processor

To the far left is the first processor of the pipeline named *GetFile*.
Its purpose is to obtain the file from the directory specified, convert
it to a FlowFile and pass it further down to the other processors. We
will use it to explain the configuration process. To configure the
processor select and press configuration in the *Operate* panel or right
click and select configure. The following view will appear.


![Processor Configuration Window](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Processor_Configuration_Window.png)
Figure 17: Processor Configuration Window

There are four tabs inside the configuration window, *Settings,
Scheduling, Properties* and *Comments*. Since all the connections and
scheduling comes pre-configured in the XML we will focus solely on the
*Properties* tab. Although there are multiple properties inside, of
interest are only two. The **Input Directory** and the **Keep Source
File** properties. The **Input Directory** is the directory URL where
the mandates to be extracted are stored. The **Keep Source File**
property specifies whether you desire the processor to consume and
remove the mandate XML. Note that it is advisable to leave it as
**false** since leaving it **true** will result in the program
processing it multiple times. After finishing the configuration press
*Apply* and the processor should no longer be invalid but instead should
be in the **Stopped** state.


![Properties for Configuration](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Properties_for_Configuration.png)
Figure 18: Properties for Configuration

Following is a table with all the processors needing configuration in
the **Service Provider** flow and the **RequestValidationNode** flow,
and a description of the properties that need to be configured for each
one. Special attention is paid after for the *Wait* and *Notify*
processors since they require an extra step of configuration.

1.  **Service Provider Flow**

![Service Provider Flow Table](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Service_Provider_Flow_Config.png)
Figure 19: Service Provider Flow Table

2.  **RequestValidationNode Flow**

![Request Validation Flow Table](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Request_Validation_Node_Flow_Config.png)
Figure 20: Request Validation Flow Table

3.  **Configuring the Wait and Notify processors**

In both the Service Provider side and the Mandate Registry side there is
a pair of **Wait** and **Notify** processors which prevent an invalid
request from being sent to the Mandate Registry. After the RPaM Request
is created it gets buffered by the **Wait** processor which awaits a
release signal from the **Notify** processor which provides one once the
request has been validated correctly. If there are errors in the request
the release signal is never made and the request is left to expire
inside the **Wait** processor.

All properties inside the two processors will come pre-configured from
the XML except the **Distributed Cache Service** property. You will see
that there is value specified inside the field with the name
**DistributedMapCacheClientService** which is the service that allows
the communication of the two processors without a direct connection
between them, however to work, this service needs to be configured
together with a server that will allow the communication. To do so click
on the small arrow on the far right of the property, save the changes
and you will see the Service Provider Configuration window.


![Configuring the Distributed Service](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Configuring_Distributed_Service.png)
Figure 21: Configuring the Distributed Service

In the window you can see that the **DistributedMapCacheClientService**
is already present but has an invalid status and is disabled. Before
enabling it, we will add the server of this client service. To do so
click on the plus symbol at the top right of the table and another view
will appear with a list of components. In the search bar look for
**DistributedMapCacheServer**, select it and press add. The server will
now appear with the service in the service provider configuration
window.


![Adding the server I](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Adding_Server_I.png)
Figure 22: Adding the server I


![Adding the server II](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Adding_Server_II.png)
Figure 23: Adding the server II


![Adding the Server III](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Adding_Server_III.png)
Figure 24: Adding the Server III

After adding the server you will see that it is also disabled. Before
enabling both services, they have to be configured. To do so press the
configuration button on the far right, in the last column of the table
and a similar configuration view will appear as the one for the
processors. Go to the *Properties* tab. For the Client service specify
that the **Server Hostname** is *localhost* and make sure that for both
the server and the client the **Server Port/Port** have the same value,
i.e. they are running on the same port.


![Service configuration](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Service_Configuration.png)
Figure 25: Service configuration

After both services are configured, press the enable button first for
the server service, wait until it is finished and then do the same for
the client service.


![Enabling both services](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Enabling_Both_Services.png)
Figure 26: Enabling both services

### Configuring the Mandate Registry Side

Since there are no special components whose configuration hasn't been
covered before, a table with all the processor that need configuration
for the Mandate Registry Side follows with a description of the
properties that need to be configured.


![Mandate Registry Flow](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Mandate_Registry_Flow.png)
Figure 27: Mandate Registry Flow

1.  **Mandate Registry Flow**

![Mandate Registry Flow Table](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Mandate_Registry_Flow_Table.png)
Figure 28: Mandate Registry Flow Table

2.  **ResponseValidationNode Flow**

![Mandate Validation Node Flow Table](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Response_Validation_Node_Flow_Table.png)
Figure 29: Mandate Validation Node Flow Table

Running the configured cluster
------------------------------

After configuring all the processors in the desired cluster there
shouldn't be any invalid components left. To start the simulation for
the configured cluster go back to the initial flow, select the cluster
and hit play on the operate panel. Place the mandates in the specified
input folder and the transformation will begin automatically.


![Running the configured cluster](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Running_Configuration_Server.png)
Figure 30: Running the configured cluster

Validation Service
==================

As explained above, the proof of concept local implementation simulates
the validation of the document exchange between two different actors.
This validation consists of ensuring that the RPaM Request and RPaM
Response conform with the RPaM Ontology.

The validated aspects are the following:

-   Conformance with the RPaM model (RPaM XSDs[^5]).

-   Conformance with the RPaM Business rules (RPaM Schematron[^6]).

A service is deployed through the ISA^2^ Interoperability Test Bed[^7]
to allow the PoC participants and the organizations or Member States
interested in the RPaM Ontology, to test and validate their own Mandate
Requests and Mandate Response.

The ISA² interoperability test bed is a set of hardware and software
resources offered as a central, standards-based reusable service, to
facilitate interoperability and conformance testing. As an initiative of
the "Interoperability for Public Administrations" programme, it is a
free of charge testing solution funded by the European Commission.

It supports several use cases:

While the PoC Local Implementation simulated the transformation and
validation necessary in a cross-border e-authorisation use case, the
RPaM Validation Service exclusively allows the validation. This service
is at the disposal of the Member States already in the process of
implementing their RPaM Solution based on the PoC Local Implementation.

Prerequisites
-------------

As explained above, the RPaM Validation service is used to verify that
an exchange document used in an RPaM cross-border e-authentication use
case is conformant with the RPaM common format. In order to use the
service, an RPaM Mandate Request and RPaM Mandate Response should be
provided as an input.

The steps to prepare these documents are the following:

![Prerequisites](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Steps_Configure_Document.png)
Figure 31: RPaM Validation Prerequisites


For the Participants to this Proof of Concept, these RPaM Request and
Response were generated automatically during the Local Implementation.
However, the other organisations interested in the RPaM Validation
Service will need to follow the steps as above in order to use the RPaM
Validation Service.

Validation
----------

The RPaM Validation service is publicly available at this address:

* [https://www.itb.ec.europa.eu/rpam/upload](https://www.itb.ec.europa.eu/rpam/upload)

![ISA2 Interoperabilility Test Bed RPaM XML Validator](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/ISA2_InteOp_Test_Bed_RPaM_Validator.png)
Figure 32: ISA2 Interoperabilility Test BedRPaM XML Validator

![Validation Service Input options](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Validation_Input_Options.png)

Figure 33: Validation Service Input options

The XML artefact to be validated can be submitted in different methods:

*   File: Upload the XML Artefact.

*   Direct input: Paste the content of the XML Artefact.

*   URI: Link to the XML Artefact.

To use it, you must provide the file that you would like to validate. In
this example, it is a Response received from Finland which is going to
be validated as an RPaM Response.


![Example Validation](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Example_Validation_Finland.png)
Figure 34: Example of ValidationResults interpretation


After clicking validate, a summary of the results will be displayed.
Additionally, it is possible to download these results as an XML file, a
PDF, or to see them annotated further down.


![Validation Results Example](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Validation_Results_Example.png)
Figure 35: Validation Results Example

While the summary above reports a successful validation, the PDF report
of an Austrian Request below not respecting the business rule "The ID of
an agent should follow the following Pattern \"NUTS2016 Code + \"\_\" +
\"Number\". E.g. AT-001".

![Validation Error](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Validation_Report_Austria_Request.png)
Figure 36: PDF Validation Report -- Austrian Request

Annex A -- NiFi Components Specification
========================================

The following annex is a table with all the types of processors used for
the NiFi local Implementation with a brief description of each one.

1.  **Custom Made Processors**

![Custom Made Processors](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Custom_Made_Processors_Table.png)
Figure 37: Custom Made Processors Table
2.  **NiFi Standard Processors**

![NiFi Processors](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/NiFi_Standard_Processors_I_Table.png)

Figure 37: NiFi Standard Processors Table Part 1

![NiFi Processors](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/NiFi_Standard_Processors_II_Table.png)

Figure 38: NiFi Standard Processors Table Part 2

Annex B -- Table of Abbreviations
=================================


![TABLE OF ABBREVIATIONS](https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/Abbreviations_Table.png)

Figure 39: Table of Abbreviations

Annex C - References
====================

_Apache NiFi Download Page. (n.d.). Retrieved from https://nifi.apache.org/download.html_
_Interoperability Testbed. (n.d.). Retrieved from https://ec.europa.eu/isa2/solutions/interoperability-test-bed\_en_
_Java11 Download Page. (n.d.). Retrieved from  https://www.oracle.com/technetwork/java/javase/downloads/jdk11-downloads-5066655.html_
_NiFi Request Builder. (n.d.). Retrieved from https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/06-Proof%20of%20Concept/NiFi/nifi-requestBuilder-nar-v2.nar_
_NiFi Response Builder. (n.d.). Retrieved from https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/06-Proof%20of%20Concept/NiFi/nifi-responseBuilder-nar-v2.nar_
_RPaM Schematron. (n.d.). Retrieved from https://github.com/everis-rpam/RPaM-Ontology/tree/v1.1.0/06-Proof%20of%20Concept/XSLT-Validation_
_RPaM XSD. (n.d.). Retrieved from https://github.com/everis-rpam/RPaM-Ontology/tree/v1.1.0/06-Proof%20of%20Concept/XSDs_

[^1]: Java 11 Download Page -
    <https://www.oracle.com/technetwork/java/javase/downloads/jdk11-downloads-5066655.html>

[^2]: Apache NiFi Download Page -
    <https://nifi.apache.org/download.html>

[^3]: Nifi Request Builder -
    <https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/06-Proof%20of%20Concept/NiFi/nifi-requestBuilder-nar-v2.nar>

[^4]: Nifi Response Builder -
    <https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/06-Proof%20of%20Concept/NiFi/nifi-responseBuilder-nar-v2.nar>

[^5]: RPaM XSDs -
    <https://github.com/everis-rpam/RPaM-Ontology/tree/v1.1.0/06-Proof%20of%20Concept/XSDs>

[^6]: RPaM Schematrons -
    <https://github.com/everis-rpam/RPaM-Ontology/tree/v1.1.0/06-Proof%20of%20Concept/XSLT-Validation>

[^7]: Interoperability Testbed -
    <https://ec.europa.eu/isa2/solutions/interoperability-test-bed_en>
