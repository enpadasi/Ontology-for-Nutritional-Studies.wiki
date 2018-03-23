In this page we will briefly explain how to browse and edit ONS using the software Protégé. 

## Protégé

Protégé is one of the most widely used free and open-source ontology editor programs. It is supported by a wide and active community providing abundant sources for information on its usage (i.e. video tutorial, wiki pages, proper courses).

The first starting resource is the Protégé wiki pages (["home"](https://protegewiki.stanford.edu/wiki/Main_Page) and ["getting started"](https://protegewiki.stanford.edu/wiki/Protege4GettingStarted))) but there are also some video tutorial on Youtube, visually illustrating the basic functionality and usage. 

_Installation:_ Protégé can be installed locally following information and instruction [here](https://protege.stanford.edu/products.php#desktop-protege)

_Online version:_ Protégé can also be used as its online version, [Web Protégé](https://webprotege.stanford.edu/)

## Download ONS

To edit ONS locally using Protégé, the user first need to download the ontology raw file. This can be done in various ways: 
1. _From the Github repository:_ the latest release version will always be located in enpadasi/Ontology-for-Nutritional-Studies/src/ontology/ ([here](https://github.com/enpadasi/Ontology-for-Nutritional-Studies/tree/master/src/ontology)). Only the .owl file is needed for importing ONS in Protégé, and this can be simply downloaded from here by right click -> save as 

2.  _From the Github repository:_ alternatively, you can download the whole master branch of ONS repository from the [main page](https://github.com/enpadasi/Ontology-for-Nutritional-Studies) 

![Download ONS repository](https://github.com/enpadasi/Ontology-for-Nutritional-Studies/blob/master/src/wiki/download1.png)

3. _From [Bioportal](http://bioportal.bioontology.org/ontologies/ONS/?p=summary):_ Upon opening, the Bioportal summary page for ONS is shown, reporting download link for the OWL format 

![Home page of ONS on Bioportal](https://github.com/enpadasi/Ontology-for-Nutritional-Studies/blob/master/src/wiki/Bioportal2.png)


The downloaded OWL file can be directly opened in Protégé (from the main window of the program select File -> Open... and browse to the location of the .owl file). Protégé will open the main ontology file, and automatically fetch from the GitHub repository the external ontology imports.
