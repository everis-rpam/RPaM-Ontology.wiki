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

[Interoperability Testbed ](#interoperability-testbed)

[Annex A -- NiFi Components Specification](#annex-a-nifi-components-specification)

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

Figure 1: NiFi User Interface

Importing RPaM Flow XML Template
--------------------------------

On the left hand side of the browser window there will be two panels
named *Navigate* and *Operate*. If it is not so already, expand the
**Operate** panel and click on the upload template button as shown
below:


Figure 2: Importing A Template

You will be prompted to upload the RPaM-Nifi-Flow XML template provided
with the processors. After the upload is done the processor flow will
not appear directly and has to be added manually. To do so, on the top
left next to the NiFi logo can be seen all the component types that the
application provides. Drag and drop as shown the one named *Template* to
the center of the screen and window will appear with the template that
you just added.


Figure 3 Inserting A Template 1


Figure 4 Inserting A Template 2

After pressing add you should see the following processor flow in the
browser window.


Figure 5: RPaM Flow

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


Figure 6: Example of a NiFi processor with an input and output
connection

Note that for the purposes of the configuration we will use the **Name**
of the processor which is customizable when referencing one and not the
**Type**. Since there could be multiple of the same processor types in a
given flow, their names have been changed for an easier navigation. To
understand the difference between the **Name** and the **Type** of a
processor please have a look at **Figure 7**. A full list of all the
NiFi processors types used can be found at **Annex A -- NiFi Components
Specification.**


Figure 7: RPaM Processor Diagram


Figure 8: Example of a NiFi processing group

### NiFi Flow Controls

Each processor or processing group can exists in multiple states. For
the purposes of this local implementation only four will be relevant.
They are displayed next to the processor with the following symbols:

+--------------+------------------------------------------------------+
| -   Running  | ![](media/image10.png){width="0.16668963254593175in" |
|              | height="0.16668963254593175in"}                      |
+==============+======================================================+
| -   Stopped  | ![](media/image11.png){width="0.15627187226596675in" |
|              | height="0.15627187226596675in"}                      |
+--------------+------------------------------------------------------+
| -   Disabled | ![](media/image12.png){width="0.15671587926509187in" |
|              | height="0.1716415135608049in"}                       |
+--------------+------------------------------------------------------+
| -   Invalid  |                                                      |
|              |                                                      |
+--------------+------------------------------------------------------+

Each processor can be manually configured by right clicking on it and
choosing the desired state or multiple can be selected together and
configured through the *Operate* panel mentioned before on the right
side of the browser.


Figure 9: Processor configuration

By default after the importation of the NiFi Template all processors
will be in either a Stopped or an Invalid state. If any are disabled
enable them now. If the processor is in an invalid state it has to be
configured which will be covered further down the guide. A global view
of the number and types of states of all the components inside the flow
can be found at the top middle of the browser:


Figure 10: Global status bar

As mentioned before the processing groups are used to encapsulate
multiple processors together. The groups inside can be accessed by
double clicking on the group and the view will change to the one that is
inside that group. To move back you can click on the previous tab at the
bottom left of the browser window. Note that the last tab on the right
is the flow that you are currently viewing.



Figure 11: Flow views

Configuring the NiFi processors in the RPaM Flow
------------------------------------------------

This part of the document will go over how to configure all the
processors inside the flow. To demonstrate this we will take as an
example one of the member states specified in the flow, in this case
Austria. All of the partners have identical flows inside, the difference
is solely the values set inside the properties. In the initial window
double click on the processing group of Austria.



Figure 12: Austria configuration

### Configuring the Service Provider Side

Inside it you will see the two main processing groups which simulate the
flow of information, as defined in the PoC document, the *Service
Provider* and the *Mandate Registry*.



Figure 13

Going further, inside the Service Provider side we have the following
pipeline.



Figure 14: GetFile Processor

To the far left is the first processor of the pipeline named *GetFile*.
Its purpose is to obtain the file from the directory specified, convert
it to a FlowFile and pass it further down to the other processors. We
will use it to explain the configuration process. To configure the
processor select and press configuration in the *Operate* panel or right
click and select configure. The following view will appear.



Figure 15: Processor Configuration Window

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



Figure 16: Properties for Configuration

Following is a table with all the processors needing configuration in
the **Service Provider** flow and the **RequestValidationNode** flow,
and a description of the properties that need to be configured for each
one. Special attention is paid after for the *Wait* and *Notify*
processors since they require an extra step of configuration.

1.  **Service Provider Flow**

+----------------------+----------------------+----------------------+
| Processor            | Description          | Properties           |
+======================+======================+======================+
| MandateTransformer   | Transforms a MS      | -   **XSLT File      |
|                      | Mandate to an RPaM   |     Name** - The     |
|                      | Mandate.             |     provided XSLT    |
|                      |                      |     file that does   |
|                      |                      |     the              |
|                      |                      |     transformation.  |
+----------------------+----------------------+----------------------+
| RP                   | Creates the RPaM     | -   **Empty Mandate  |
| aMRequestBuilder\_V2 | Request.             |     Request          |
|                      |                      |     Location** --    |
|                      |                      |     The URL of the   |
|                      |                      |     empty mandate    |
|                      |                      |     request          |
|                      |                      |     provided.        |
|                      |                      |                      |
|                      |                      | -   **Mandate        |
|                      |                      |     Expected** - A 0 |
|                      |                      |     or 1 value       |
|                      |                      |     whether the      |
|                      |                      |     mandate is       |
|                      |                      |     wanted back      |
|                      |                      |     inside the       |
|                      |                      |     response.        |
|                      |                      |                      |
|                      |                      | -   **Recipient      |
|                      |                      |     Name** - The     |
|                      |                      |     name of the      |
|                      |                      |     recipient of the |
|                      |                      |     request.         |
|                      |                      |                      |
|                      |                      | -   **Recipient      |
|                      |                      |     Endpoint** - The |
|                      |                      |     URI endpoint of  |
|                      |                      |     the recipient.   |
|                      |                      |                      |
|                      |                      | -   **Recipient      |
|                      |                      |     ID** - The ID of |
|                      |                      |     the recipient.   |
|                      |                      |                      |
|                      |                      | -   **Issuer         |
|                      |                      |     Name** - The     |
|                      |                      |     Name of the      |
|                      |                      |     issuer of the    |
|                      |                      |     request.         |
|                      |                      |                      |
|                      |                      | -   **Issuer         |
|                      |                      |     Endpoint** - The |
|                      |                      |     URI endpoint of  |
|                      |                      |     the Issuer.      |
|                      |                      |                      |
|                      |                      | -   **Issuer ID** -  |
|                      |                      |     The ID of the    |
|                      |                      |     issuer.          |
+----------------------+----------------------+----------------------+
| OutputRPaMRequest/   | Outputs the Created  | -   **Directory** -  |
|                      | RPaM                 |     The URL of the   |
| OutputRPamResponse   | Request/Response.    |     output directory |
|                      |                      |     for the file.    |
|                      |                      |                      |
|                      |                      | -   **Conflict       |
|                      |                      |     Resolution       |
|                      |                      |     Strategy** -     |
|                      |                      |     Specify what     |
|                      |                      |     actions should   |
|                      |                      |     be taken if a    |
|                      |                      |     file with the    |
|                      |                      |     same name        |
|                      |                      |     already exists   |
|                      |                      |     in the           |
|                      |                      |     directory.       |
+----------------------+----------------------+----------------------+
| GetFile              | Extracts the MS      | -   **Input          |
|                      | mandates from the    |     Directory** -    |
|                      | specified directory. |     The directory    |
|                      |                      |     where the MS     |
|                      |                      |     mandates are     |
|                      |                      |     stored.          |
|                      |                      |                      |
|                      |                      | -   **Keep Source    |
|                      |                      |     File** - A       |
|                      |                      |     **true** or      |
|                      |                      |     **false** option |
|                      |                      |     whether it is    |
|                      |                      |     desired to keep  |
|                      |                      |     the mandates in  |
|                      |                      |     the directory    |
|                      |                      |     after            |
|                      |                      |     extraction.      |
+----------------------+----------------------+----------------------+

2.  **RequestValidationNode Flow**

+----------------------+----------------------+----------------------+
| Processor            | Description          | Properties           |
+======================+======================+======================+
| Schematr             | Validates the RPaM   | -   **XSLT File      |
| onValidation-Request | Request based on the |     Name** - The     |
|                      | business rules       |     provided XSLT    |
|                      | specified in the     |     file that does   |
|                      | XSLT.                |     the validation.  |
+----------------------+----------------------+----------------------+
| Out                  | Outputs the results  | -   **Directory** -  |
| putRequestValidation | from the validation  |     The URL of the   |
|                      | in the directory     |     output directory |
|                      | specified.           |     for the file.    |
|                      |                      |                      |
|                      |                      | -   **Conflict       |
|                      |                      |     Resolution       |
|                      |                      |     Strategy** -     |
|                      |                      |     Specify what     |
|                      |                      |     actions should   |
|                      |                      |     be taken if a    |
|                      |                      |     file with the    |
|                      |                      |     same name        |
|                      |                      |     already exists   |
|                      |                      |     in the           |
|                      |                      |     directory.       |
+----------------------+----------------------+----------------------+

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

![](media/image22.png){width="3.7238812335958005in"
height="2.7382349081364827in"}

Figure 17: Configuring the Distributed Service

In the window you can see that the **DistributedMapCacheClientService**
is already present but has an invalid status and is disabled. Before
enabling it, we will add the server of this client service. To do so
click on the plus symbol at the top right of the table and another view
will appear with a list of components. In the search bar look for
**DistributedMapCacheServer**, select it and press add. The server will
now appear with the service in the service provider configuration
window.



Figure 18: Adding the server I



Figure 19: Adding the server II



Figure 20: Adding the Server III

After adding the server you will see that it is also disabled. Before
enabling both services, they have to be configured. To do so press the
configuration button on the far right, in the last column of the table
and a similar configuration view will appear as the one for the
processors. Go to the *Properties* tab. For the Client service specify
that the **Server Hostname** is *localhost* and make sure that for both
the server and the client the **Server Port/Port** have the same value,
i.e. they are running on the same port.



Figure 21: Service configuration

After both services are configured, press the enable button first for
the server service, wait until it is finished and then do the same for
the client service.



Figure 22: Enabling both services

### Configuring the Mandate Registry Side

Since there are no special components whose configuration hasn't been
covered before, a table with all the processor that need configuration
for the Mandate Registry Side follows with a description of the
properties that need to be configured.



Figure 23: Mandate Registry Flow

1.  **Mandate Registry Flow**

+-----------------+------------------------+------------------------+
| Processor       | Description            | Properties             |
+=================+========================+========================+
| responseBuilder | Receives the Mandate   | -   **Empty Mandate    |
|                 | Request and checks the |     Response           |
|                 | mandate registry for a |     Location** - The   |
|                 | similar mandate.       |     URL of the empty   |
|                 | Depending on the       |     mandate response   |
|                 | information that it    |     provided.          |
|                 | receives it constructs |                        |
|                 | the Mandate Response   | ```{=html}             |
|                 | to be sent back to the | <!-- -->               |
|                 | Service Provider.      | ```                    |
|                 |                        | -   **Mandate Registry |
|                 |                        |     Location** - The   |
|                 |                        |     URL of the         |
|                 |                        |     directory where    |
|                 |                        |     all the registry   |
|                 |                        |     mandates are       |
|                 |                        |     located.           |
+-----------------+------------------------+------------------------+
| Wait            | Buffers the Mandate    | -   **Distributed      |
|                 | Response until it is   |     Cache Service**    |
|                 | validated.             |     \-- The client     |
|                 |                        |     service that the   |
|                 |                        |     *Wait & Notify*    |
|                 |                        |     processors use to  |
|                 |                        |     communicate        |
|                 |                        |     through.           |
+-----------------+------------------------+------------------------+

2.  **ResponseValidationNode Flow**

+----------------------+----------------------+----------------------+
| Processor            | Description          | Properties           |
+======================+======================+======================+
| Schematro            | Validates the RPaM   | -   **XSLT File      |
| nValidation-Response | Response based on    |     Name** - The     |
|                      | the business rules   |     provided XSLT    |
|                      | specified in the     |     file that does   |
|                      | XSLT.                |     the validation.  |
+----------------------+----------------------+----------------------+
| Outp                 | Outputs the results  | -   **Directory** -  |
| utResponseValidation | from the validation  |     The URL of the   |
|                      | in the directory     |     output directory |
|                      | specified.           |     for the file.    |
|                      |                      |                      |
|                      |                      | -   **Conflict       |
|                      |                      |     Resolution       |
|                      |                      |     Strategy** -     |
|                      |                      |     Specify what     |
|                      |                      |     actions should   |
|                      |                      |     be taken if a    |
|                      |                      |     file with the    |
|                      |                      |     same name        |
|                      |                      |     already exists   |
|                      |                      |     in the           |
|                      |                      |     directory.       |
+----------------------+----------------------+----------------------+
| O                    | Outputs the response | -   **Directory** -  |
| utputInvalidResponse | to the specified     |     The URL of the   |
|                      | directory if after   |     output directory |
|                      | the validation it    |     for the file.    |
|                      | was determined that  |                      |
|                      | the response was     | -   **Conflict       |
|                      | invalid              |     Resolution       |
|                      |                      |     Strategy** -     |
|                      |                      |     Specify what     |
|                      |                      |     actions should   |
|                      |                      |     be taken if a    |
|                      |                      |     file with the    |
|                      |                      |     same name        |
|                      |                      |     already exists   |
|                      |                      |     in the           |
|                      |                      |     directory.       |
+----------------------+----------------------+----------------------+
| Notify               | Notifies the *Wait*  | -   **Distributed    |
|                      | processor that the   |     Cache Service**  |
|                      | response has been    |     \-- The client   |
|                      | validated            |     service that the |
|                      | successfully         |     *Wait & Notify*  |
|                      |                      |     processors use   |
|                      |                      |     to communicate   |
|                      |                      |     through.         |
+----------------------+----------------------+----------------------+

Running the configured cluster
------------------------------

After configuring all the processors in the desired cluster there
shouldn't be any invalid components left. To start the simulation for
the configured cluster go back to the initial flow, select the cluster
and hit play on the operate panel. Place the mandates in the specified
input folder and the transformation will begin automatically.



Figure 24: Running the configured cluster

Interoperability Testbed
========================

For the purposes of allowing our partners and all those interested to
test and validate their own Mandate Requests and Mandate Response XML
files we have deployed a service though the ISA^2^ Interoperability Test
Bed which can be accessed through the following link:

-   <https://www.itb.ec.europa.eu/rpam/upload>



Figure 25: ISA2 Interoperabilility Test Bed RPaM XML Validator

To use the service you have to provide the file that you would like to
validate, in this example it is a Response received from Finland which
is going to be validated as an RPaM Response.



Figure 26: Example of Validation

After pressing validate, bellow you will see a summary of the results
and an option to download them as XML, PDF or see them annotated further
down.



Figure 27: Validation Results

Annex A -- NiFi Components Specification
========================================

The following annex is a table with all the types of processors used for
the NiFi local Implementation with a brief description of each one.

1.  **Custom Made Processors**

  Processor Type              Bundle                                      Description                                                                                                Inputs(FlowFile)       Outputs(FlowFile)
  --------------------------- ------------------------------------------- ---------------------------------------------------------------------------------------------------------- ---------------------- -----------------------
  RPaMRequestBuilder\_V2 v2   eu.everis.rpam - nifi-requestBuilder-nar    Creates an RPaM Mandate Request based on RPaM Mandate.                                                     RPaM Mandate           RPaM Mandate Request
  responseBuilder v2          eu.everis.rpam - nifi-responseBuilder-nar   Verifies that the sought mandate exists in the mandate registry and constructs the RPaM Mandate Response   RPaM Mandate Request   RPaM Mandate Response

2.  **NiFi Standard Processors**

  Processor Type    Bundle                                            Description                                                                                                                                                                                                                                                                        Version
  ----------------- ------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- -----------
  GetFile           **org.apache.nifi - nifi-standard-nar**           **Creates FlowFiles from files in a directory. NiFi will ignore files it doesn\'t have at least read permissions for.**                                                                                                                                                            **1.9.2**
  TransformXML      **org.apache.nifi - nifi-standard-nar**           **Applies the provided XSLT file to the flowfile XML payload. A new FlowFile is created with transformed content and is routed to the \'success\' relationship. If the XSL transform fails, the original FlowFile is routed to the \'failure\' relationship.**                     **1.9.2**
  LogAttribute      **org.apache.nifi - nifi-standard-nar**           **Emits attributes of the FlowFile at the specified log level.**                                                                                                                                                                                                                   **1.9.2**
  PutFile           **org.apache.nifi - nifi-standard-nar**           **Writes the contents of a FlowFile to the local file system.**                                                                                                                                                                                                                    **1.9.2**
  Wait              **org.apache.nifi - nifi-standard-nar**           **Routes incoming FlowFiles to the \'wait\' relationship until a matching release signal is stored in the distributed cache from a corresponding Notify processor. When a matching release signal is identified, a waiting FlowFile is routed to the \'success\' relationship.**   **1.9.2**
  Notify            **org.apache.nifi - nifi-standard-nar**           **Caches a release signal identifier in the distributed cache, optionally along with the FlowFile\'s attributes. Any flow files held at a corresponding Wait processor will be released once this signal in the cache is discovered.**                                             **1.9.2**
  RouteOnContent    **org.apache.nifi - nifi-standard-nar**           **Applies Regular Expressions to the content of a FlowFile and routes a copy of the FlowFile to each destination whose Regular Expression matches.**                                                                                                                               **1.9.2**
  UpdateAttribute   **org.apache.nifi - nifi-update-attribute-nar**   **Updates the Attributes for a FlowFile by using the Attribute Expression Language and/or deletes the attributes based on a regular expression.**                                                                                                                                  **1.9.2**
