This built-in library provides methods for querying OWL TBox axioms using the [https://github.com/protegeproject/swrlapi/wiki/SQWRL SQWRL] query language. 
This built-in library is part of one of the three [https://github.com/protegeproject/swrlapi/wiki/OWLAxiomsSWRLBuiltInLibraries SWRLAPI OWL axiom querying libraries] and can be used in combination with the [https://github.com/protegeproject/swrlapi/wiki/SWRLABoxBuiltInLibrary ABox] and [https://github.com/protegeproject/swrlapi/wiki/SWRLRBoxBuiltInLibrary RBox] built-in libraries to query all OWL axiom types in an ontology.

This library defines the following built-ins:

* '''sca'''
* '''eca'''
* '''dca'''
* '''fopa'''
* '''ifopa'''
* '''fdpa'''
* '''opda'''
* '''opra'''
* '''dpda'''
* '''dpra'''
* '''dda'''
* '''dua'''
* '''hka'''
== Examples ==

List all OWL class pairs used in OWL subclass axioms:

    tbox:sca(?csub, ?csup) -> sqwrl:select(?csub, ?csup)