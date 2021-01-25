[Changelog](https://github.com/eclipse/capella/compare/2463c64f06796613e5a218ad0f791dc1b3eba7be...v5.0.0-S20200929) - [Pending reviews](https://github.com/eclipse/capella/pulls?q=is%3Apr++is%3Aopen+base%3Amaster) - [Currently planned issues](https://bugs.eclipse.org/bugs/buglist.cgi?list_id=19961472&product=Capella&query_format=advanced&target_milestone=5.0.0)

## Clarity
* The new released version will be the "5.0", not the "1.5.0". The first "1." was misleading as previously major releases were versioned like patch releases and patch releases were versioned like micro releases.
* Replaced legacy file extension melodymodeller to capella, removing last reference to the initial prototype prior to moving to open source.
    
## Usability
* Designed consistent view icons.
* Improved the Capella UI theme.
* Simplified the installation by embedding OpenJDK in the product.

## Others
* Improved performance
* Replaced Patterns functionality in the methodology with REC/RPL.
* Added Java 11 compatibility
* Migrated to Eclipse Platform 2020-06
* In addition to the changes that we contributed in Eclipse (theme contributions and other fixes), we benefit from many other changes contributed by the Eclipse community more details: ([4.16](www.eclipse.org/eclipse/news/4.16/), [4.15](www.eclipse.org/eclipse/news/4.15/), [4.14](www.eclipse.org/eclipse/news/4.14/), [4.13](www.eclipse.org/eclipse/news/4.13/))

## Developper Changes
* [Metamodel changes](https://github.com/eclipse/capella/blob/master/doc/plugins/org.polarsys.capella.doc/html/Release%20note/M2_1.4.x_to_5.0.0.mediawiki)
* API changes ([Capella](https://github.com/eclipse/capella/blob/master/doc/plugins/org.polarsys.capella.doc/html/Release%20note/API_1.4.x_to_5.0.0.mediawiki) - [Sirius](https://www.eclipse.org/sirius/doc/Release_Notes.html#sirius6.4.1) - [Diffmerge](https://wiki.eclipse.org/EMF_DiffMerge/New_And_Noteworthy#v0.13.0))

### How to migrate extensions from 1.4.x to 5.0.0
- File *.melodymodeller have been renamed to *.capella
- nsUri have upgraded to 5.0.0
- Diffmerge API have slightly changed (mostly imports and rename of classes) (see Diffmerge API and [Capella adaptation](https://github.com/eclipse/capella/pull/397/files))
