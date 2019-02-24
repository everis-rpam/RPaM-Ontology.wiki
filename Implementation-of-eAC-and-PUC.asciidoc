*_Disclaimer_*

_The information and views set out in this publication are those of the author and do not necessarily reflect the official opinion of the European Commission. The Commission does not guarantee the accuracy of the data included in this document. Neither the Commission nor any person acting on the Commission’s behalf may be held responsible for the use which may be made of the information contained therein._

_© European Union, 2019_

== The use of the Core Criterion and Evidence Vocabulary in RPaM
_author: Enric Staromiejski, everis_

=== Implementation of eAuthorisation criteria

eAuthorisation criteria (eAC, tuples of information requirement cum optional constraint) go in the eBusiness Documents along with the mandate. In those documents, they are realisations (i.e. individuals or instances) of the class link:https://github.com/everis-rpam/RPaM-Ontology/wiki/Conceptual-Model-v1.1#ccev-[ccev:Criterion]. In this link:[example] you will find how an eMandate Request sent by a non-harmonised service specifies one of such eAC. This other link:[example] contains the response.

image::https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/eAC_location.png[eAC location, width="550", align="center"]

For the representation of the Criterion class see the 
link:https://github.com/everis-rpam/RPaM-Ontology/wiki/Conceptual-Model-v1.1#CCEV-[CCEV diagram] and notice that:

* One criterion is composed of at least one group of criterion properties;
* One criterion property can be a `ccev:informationRequirement` asking for one, and only one, value amongst the possible types defined in the class `ccev:CriterionPropertyDatum`;
* Alternatively (see the _disjoint_ axiom), one of the types of values defined in the `ccev:CriterionPropertyDatum` can be used to establish a `ccev:constraint`.
* One information requirement can be responded with a collection of data (multiple instances of `ccev:CriterionPropertyDatum`), provided that _all the values of the collection are of the same data type_;
* Similarly, one constraint may be defined using a collection  of values of the same data type;
* One criterion can refer to multiple legal basis (class `ccev:Legislation`); 
* The veracity of one criterion can be supported by means of one or more references to evidences.

The fragment of code below is an example of an eAC in an eMandateRequest:

[code, ttl]
----

:Meecp7 a ccev:Criterion ;
	ccev:id [ccts:identifierValue "503faff0-9c27-47fe-97de-957ebf9921f1"; ccts:schemeID "UUID"; ccts:schemeVersionID "1"] ;
	a ccev:CriterionPropertyGroup ;
	  ccev:id [ccts:identifierValue "765a22d8-d403-4dfa-99a8-6647f67f8bb1"; ccts:schemeID "UUID"; ccts:schemeVersionID "2"] ;
	ccev:group 
	[
##This CriterionProperty is aBn InformationRequirement(IR), the datum value expected will be provided in the eMandate Response submitted back by the eMandate Registry. 
            ccev:property 
            [
	     ccev:id [ccts:identifierValue "95ff5212-6c61-4cbc-8bd9-4e8ce5c6354f"; ccts:schemeID "UUID"; ccts:schemeVersionID "3"] ;
	     ccev:description "Activity of an economic operatior for eProcurement acts"@en ; 
##Atypical Information Requirements should be created in a central European registry/repository so they can be reused by other SP services (We are recomending to use eCertis)
	     ccev:type ac:EPROC_EO_OPERATOR_ACTIVITY
##The following could be one example of a valid response as the code provided is a decendant of the one specified in the constraint. See below.
##ccev:constraint [ ccev:datumCode [ccts:codeValue "33196008-2"^^xsd:normalizedString ]] ]
	   ] ;
	     ccev:property
	[
	     ccev:id [ccts:identifierValue "936306dd-e819-45fc-acd7-4ee9ec6f9a55"; ccts:schemeID "UUID"; ccts:schemeVersionID "4"] ;
	     ccev:description "The service provider will not accept CPV codes which are not under the CPV code"@en ; 	##Atypical Information Requirements should be created in a central European registry/repository so they can be reused by other SP services (We are recomending to use eCertis)
	     ccev:type ac:CPV_CODE_CONSTRAINT ;
	     ccev:constraint [ccev:datumCode [ccts:codeValue "33196000-0"^^xsd:normalizedString ]] 
	]								
      ]
      .
----				

And, the fragment of code below shows how the eMandateResponse would look like:

[code, ttl]
----
:Meecp7 a ccev:Criterion ;
          ccev:id [ccts:identifierValue "503faff0-9c27-47fe-97de-957ebf9921f1"; ccts:schemeID "UUID"; ccts:schemeVersionID "1"] ;
        a ccev:CriterionPropertyGroup ;
	  ccev:id [ccts:identifierValue "765a22d8-d403-4dfa-99a8-6647f67f8bb1"; ccts:schemeID "UUID"; ccts:schemeVersionID "2"] ;
	ccev:group 
         [
Response submitted back by the eMandate Registry. 
           ccev:property 
           [
           ccev:id [ccts:identifierValue "042dd745-7018-46b4-b780-0c42dd0a7e18"; ccts:schemeID "UUID"; ccts:schemeVersionID "5"] ;
	   ccev:constraint [ ccev:datumCode [ccts:codeValue "33196008-2"^^xsd:normalizedString ]] 
	   ]			
	]
	.
----

=== Implementation of a PUC
Constraints on the use of powers (Power Use Contraints, or PUC) are defined in the Mandate. See the diagram link:https://github.com/everis-rpam/RPaM-Ontology/wiki/Conceptual-Model-v1.1#mandate-[Mandate], in the link:https://github.com/everis-rpam/RPaM-Ontology/wiki/Conceptual-Model-v1.1[RPaM Conceptual Data Model] to understand the relation between PUC and the mandate and their role in the RPaM Ontology. In this 
link:https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/07-Testing/examples/Mandates-Dataset-example-1.ttl[example] of mandate dataset you can see how the PUC are defined as _mandatorConstraint_ and _mandateeConstraint_ object properties linking the mandate `rpam:Power` to the `ccev:CriterionProperty` (where the constraint and the associated datum are defined).

image::https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/08-Art/images/PUC_location.png[PUC location, align="center", width="550"]

The following fragment of code shows how to implement a PUC.

[code, ttl]
----
# PUC defining a financial threshold
:Meecp21 a ccev:CriterionProperty ;
        # See the skos code list "MorMeeConstraintType.ttl" for the definitions of PUC types
    	ccev:type ct:FinancialCeil ; 			
        # Notice the use of the ISO 15000-5 CCTS data type "Amount"
	ccev:constraint [ccev:datumAmount [ccts:amountValue "10000.00"^^xsd:decimal ; ccts:currencyID "EUR"]] 

# PUC defining the period of validity of a mandatee's power
:Morcp22 a  ccev:CriterionProperty ;
	ccev:type ct:ValidityPeriod ;
        # In absence of the ubl:startDate element, the ubl:startDate of the mandate lifeSpan can be used
	ccev:constraint [ccev:datumPeriod [ ubl:endDate "2025-12-12"^^xsd:date ]]

# ... etc. See examples of mandator's and mandatee's constraints in the folder 07-Testing/examples
----
Notice that the constraint needs to refer to where it as been defined as a concept (the range of the element `ccev:type` is a link:https://en.wikipedia.org/wiki/Simple_Knowledge_Organization_System[SKOS Concept]). These concepts are defined in a link:https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/03-Syntax_Bindings/OWL-DL-TTL/rpam/thesauri/MorMeeConstraintType.ttl[code list] (see also this link:https://github.com/everis-rpam/RPaM-Ontology/blob/v1.1.0/03-Syntax_Bindings/OWL-DL-TTL/rpam/thesauri/MorMee-PowerConstraints.xlsx[spread-sheet]).

As a rule "_implementations of a PUC must use this code list to refer to the type of constraint being implemented_".