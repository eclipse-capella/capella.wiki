### Breakdown

* **Common**: Generic plugins, independent from Capella metamodel. Used by various plugins ;
* **Core**: Plugins dependent from Capella metamodel (Regarding charts, transitions, model validation, queries on semantic browser, property views, etc.) ;
* **Legacy** : Obsolete dependencies ;
* **Doc**: Capella documentation plugins - documentation as Eclipse documentation (e.g. Eclipse help menu) ;
* **M2**: Capella metamodel (ecore files) ;
* **Releng** : Code generation plugins (Generate Capella EMF code from ecore metamodels), target platform definition and product definition.

### Generate Metamodel

This step can only be done in a Capella Studio environment

* Import all releng project, *gen, *.gen.edit from core and common plugins, and m2 folder ;
* Import in your workspace *emde.model and *emde plugins from Capella Studio.
* Do your modifications into m2 folder ecore (data.def) ;
* Run EGF Activity org.polarsys.capella.common.extension.migration.egf / G3&G4, this will copy data.def M2 into data.gen ;
* Run org.polarsys.capella.core.egf root EGF Activity to generate EMF code.

## Documentation

Capella documentation is stored in Capella Git repository [doc](https://github.com/eclipse/capella/blob/master/doc) folder.

To create/update documentation, Mylyn/Wikitext must be installed in you IDE (which shall be already the case)

### Contribute html documentation

Contribute to the extension point `org.eclipse.help.toc`;

Ensure that:

`plugin.xml` contains the contribution to the `org.eclipse.help.toc` extension point. 

`toc.xml` root element references an anchor defined in the main table of contents [org.polarsys.capella.doc/toc.xml#&lt;anchor&gt;](https://github.com/eclipse/capella/blob/master/doc/plugins/org.polarsys.capella.doc/toc.xml#L312)

Contribute to the documentation modifying a Mediawiki file in the `<html>/*.mediawiki`. In case of a creation of a new Mediawiki file, do not forget to update the `toc.xml` in order to create a new Topic accordingly.

### Generate HTML documentation

Before testing the contribution, the documentation first needs to be transformed into HTML.

To do so, right-click on the `build.xml` file and select `Run as > External Tools Configuration...` Ensure that in JRE tab, the option `Run in the same JRE as the workspace` is selected. Then press `Run button`. The generation starts and in logged in the console window.

When the generation ends with success, you can test it by launching Capella target platform then launching the Help menu.
