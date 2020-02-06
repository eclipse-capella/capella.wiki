
Each directory is composed by two sub-directories, features and plugins.
Capella source code is organized as follow:

    Common: Generic plugins, independent from Capella metamodel. Used by various plugins ;
    Core: Plugins dependent from Capella metamodel (Regarding charts, transitions, model validation, queries on semantic browser, property views, etc.) ;
    Legacy : Obsolete dependencies ;
    Doc: Capella documentation plugins - documentation as Eclipse documentation (e.g. Eclipse help menu) ;
    M2: Capella metamodel (ecore files) ;
    Releng : Code generation plugins (Generate Capella EMF code from ecore metamodels) and generation of builds and continuous integration jobs (Maven/Tycho).

![](images/build-capella.svg)

