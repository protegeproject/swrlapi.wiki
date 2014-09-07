The SWRLAPI is a development environment for working with the [http://en.wikipedia.org/wiki/Web_Ontology_Language OWL]-based [http://www.w3.org/Submission/SWRL/ SWRL] rule language. It includes graphical tools for editing and executing SWRL rules and provides and array of Java APIs for working with rules. A SWRL-based OWL query language called SQWRL is also provided. 

An introduction to the SWRL language can be found [XXX?SWRLLanguageFAQ here]. An introduction to SQWRL can be found [XXX?SQWRL here]. 

The SWRLAPI has several software components: 

* '''SWRL Editor''' The editor supports editing of SWRL rules in an OWL ontology. See the [XXX?SWRLEditorFAQ SWRL Editor FAQ] for more details. 

* '''Java APIs''' The SWRLAPI provides a collection of Java APIs to work with SWRL rules. These are documented [XXX?SWRLAPI here]. 

* '''SWRL Built-in Libraries''' A number of built-in libraries are provided by the SWRLTab. These include an implementation of the core SWRL built-ins defined in the [http://www.w3.org/Submission/SWRL/ SWRL Submission] and built-ins for querying OWL ontologies. The libraries are documented [XXX?SWRLTabBuiltInLibraries here]. 

* '''SQWRL Query Tab''' The query tab provides a graphical interface to display the results of SQWRL queries. It is documented [XXX?SQWRL here]. 

* '''SQWRL Query API''' This API provides a JDBC-like Java interface to retrieve the result of SQWRL queries. It is documented [XXX?SQWRLQueryAPI here]. 

* '''SWRL Temporal Ontology and Library''' The SWRLAPI provides an array of mechanisms for modeling, reasoning with, and querying temporal information. They are documented [XXX?SWRLTabTemporal here]. 

* '''SWRL Built-in Bridge''' [XXX?SWRLBuiltInFAQ SWRL built-ins] are user-defined predicates that can be used in SWRL rules. The SWRLTab has a subcomponent called the [XXX?SWRLBuiltInBridge built-in bridge] that provides a mechanism to define Java implementations of SWRL built-ins. These implementations can then be dynamically loaded by the bridge and invoked from a rule engine. 

* '''SWRL Bridge''' The bridge provides the infrastructure necessary to incorporate third party rule engines to execute SWRL rules. See the [XXX?SWRLRuleEngineBridgeFAQ SWRL Rule Engine Bridge FAQ] for more details. 

* '''SWRL Drools Bridge''' A bridge for the Drools rule engine is provided in the standard SWRLAPI distribution.
It is documented [XXX?SWRLDroolsBridge here].
A user interface called the SWRLDroolsTab is also provided to interact with this bridge.
It is documented [XXX?SWRLDroolsBridge here]. 

== Citing in Publications  ==

To cite general use of the SWRLAPI in a publication, use the following paper: 

* "Supporting Rule System Interoperability on the Semantic Web with SWRL" M.J. O'Connor, H. Knublauch, S.W. Tu, B. Grossof, M. Dean, W.E. Grosso, M.A. Musen. ''4th International Semantic Web Conference ([http://iswc2005.semanticweb.org/ ISWC])'', Galway, Ireland, Springer Verlag, LNCS 3729, 974-986, 2005. 

SQWRL can be cited as follows: 

* "SQWRL: a Query Language for OWL" M. J. O'Connor and A. K. Das. ''OWL: Experiences and Directions ([http://www.webont.org/owled/2009/ OWLED]), 6th International Workshop'', Chantilly, VA, 2009. 

The SWRLAPI's temporal functionality is covered in the following paper: 

* "A Method for Representing and Querying Temporal Information in OWL" M. J. O'Connor and A. K. Das. ''Biomedical Engineering Systems and Technologies (Selected Papers)'', Springer Verlag, CCIS 127, 97-110, 2011. 

The reasoner used by the SWRLAPI is described here: 

* "[http://ceur-ws.org/Vol-849/paper_31.pdf A Pair of OWL 2 RL Reasoners]" M. J. O'Connor, A.K. Das. ''OWL: Experiences and Directions ([http://webont.org/owled/2012/ OWLED]), 9th International Workshop'', Heraklion, Greece, 2012. 

Additional SWRL-related publications can be found [XXX?SWRLTabPublications here]. 

== Source Code  ==

The SWRLAPI is open source and all source code is available for download from its [https://github.com/protegeproject/swrlapi.git GitHub repository]. 

== Building  ==

Detailed information on building the SWRLTab can be found [XXX here]. 

== Author  ==

The SWRLTab was written by Martin O'Connor at [http://bmir.stanford.edu/ Stanford Center for Biomedical Informatics Research]. 

== How can I get help?  ==

Questions and comments on the SWRLAPI should be sent to the Protege mailing list (protege-user at lists dot stanford dot edu). This list is monitored by the developers of the SWRLAPI. 

