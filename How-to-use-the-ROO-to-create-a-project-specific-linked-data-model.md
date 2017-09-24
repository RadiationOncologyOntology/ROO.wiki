The ROO is an ontology but that is not sufficient in itself to create linked data. The ROO can be implemented in many, equally valid ways but if two data providers choose a different implementation, the data the provide is not (properly) linked data. This page describes one approach to create a project specific data model from the ROO.

What is being delivered
* A project specific data model in OWL
* A visualization of the project specific data model for non OWL experts
* A mapping file for D2R for a CSV data file

The running example here is a request by a collaborator to use the Varian Learning Portal to learn and validate a model. 

# 1. Understand the data and get a dummy set / sample
The user(s) need to define what date they want to be made linked. Data elements, units, ranges and context (e.g. that the research is done in a selected patient group) need to be defined.
In our example the request was for the following data elements:

_For patients with non-small-cell-lung-cancer:_

* _- Mean Heart Dose (gray)_
* _- Volume of the PTV (ml)_
* _- Survival at one year (true or false)_
* _- ECOG performance status (ECOG 0-4)_

Make or ask for a csv file with some (fake) data that captures the ranges. This will be later used to develop and show the mapping. An example can be found here.

# 2. Create a subset of the ROO, add project specific classes and properties and create individuals 
create a project specific uri 
make sure new entitiy is on label (not number) as that will give issues later on in LD-VOWL
note that individuals need to be subclasses of the things you want to see
make it for a single row of your data
ontograf for visualization

# 3. Check in LD-VOWL

# 4. Make mapping file to csv

# 5. Check in LD-VOWL

Prerequisites
jdbc driver for csv ([csvjdbc](http://csvjdbc.sourceforge.net/))
Database to RDF mapping engine ([d2rq](http://d2rq.org/)
Protégé
Blazegraph
