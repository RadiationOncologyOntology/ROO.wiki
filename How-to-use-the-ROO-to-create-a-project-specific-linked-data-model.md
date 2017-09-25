The ROO is an ontology but that is not sufficient in itself to create linked data. The ROO can be implemented in many, equally valid ways but if two data providers choose a different implementation, the data the provide is not (properly) linked data. This page describes one approach to create a project specific data model from the ROO.

What is being delivered
* A project specific data model in OWL
* A visualization of the project specific data model for non OWL experts
* A mapping file for D2R for a CSV data file

The running example here is a request by a collaborator to use the Varian Learning Portal to learn and validate a model for non-small-cell-lung-cancer. 

## 1. Understand the data and get a dummy set / sample
The user(s) need to define what date they want to be made linked. Data elements, units, ranges and context (e.g. that the research is done in a selected patient group) need to be defined.
In our example the request was for the following data elements:

_For patients with non-small-cell-lung-cancer:_

* _- Mean Heart Dose (gray)_
* _- Volume of the PTV (ml)_
* _- Survival at one year (true or false)_
* _- ECOG performance status (ECOG 0-4)_

Make or ask for a csv file with some (fake) data that captures the ranges. This will be later used to develop and show the mapping. An example can be found here: [sample data](https://raw.githubusercontent.com/wiki/RadiationOncologyOntology/ROO/files/data.csv).

## 2. Create a copy of the ROO, add project specific entities 
1. Using Protégé load the ROO 
1. Save the ROO as a new ontology using the Turtle format (Protégé seems to handle individuals better that way) e.g. [myproject].ttl 
1. Change the ontology IRI to a project specific one e.g. http://www.cancerdata.org/roo/datamodel/project/[myproject]. Do not change the ROO entities (say no to this question that Protégé asks).
1. In the File->Preferences menu select Active ontology IRI and User Supplied Name (this makes visualization later easier)
1. Add project specific entities (ones that are not yet covered by the ROO)

## 3. Create data model through asserting individuals in Protégé 
Create your data model:
* Add for one patient all concepts you need as individuals
* For sibling classes (e.g. ECOG0-4): Make sure you assert for individuals which have siblings, the subClassOf the parent class (otherwise the parent class is not visible later)
* Assert individuals for all sibling classes (e.g. ECOG0-4) and assert again the subClassOf the parent class 
* Link the individuals up with the properties you selected
* State date properties and data types 
* Ontograf can help with visualization, but it cannot be saved or exported
[[ontograf.PNG]]

link

# 3. Load data model in a SPARQL endpoint
* Upload your data model turtle file to a public SPARQL endpoint (at the moment I can't get LD-VOWL to work on localhost)

# 4. Make mapping file to csv

# 5. Check in LD-VOWL

Prerequisites
jdbc driver for csv ([csvjdbc](http://csvjdbc.sourceforge.net/))
Database to RDF mapping engine ([d2rq](http://d2rq.org/)
Protégé
Blazegraph



1. In the Refactor menu, select Copy/move/delete axioms, Axioms by definition and select the entities you need
1. Copy axioms to existing ontology and choose the one you just created
Repeat until you have all axioms you want for the data model
 
   a. Axioms
