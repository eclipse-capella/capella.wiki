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
* In addition to the changes that we contributed in Eclipse (theme contributions and other fixes), we benefit from many other changes contributed by the Eclipse community more details: ([4.16](https://www.eclipse.org/eclipse/news/4.16/), [4.15](https://www.eclipse.org/eclipse/news/4.15/), [4.14](https://www.eclipse.org/eclipse/news/4.14/), [4.13](https://www.eclipse.org/eclipse/news/4.13/))

## Developper Changes
* [Changelog](https://github.com/eclipse/capella/compare/v1.4.1...v5.0.0)
* [Metamodel changes](https://github.com/eclipse/capella/blob/master/doc/plugins/org.polarsys.capella.doc/html/Release%20note/M2_1.4.x_to_5.x.mediawiki)
* API changes ([Capella](https://github.com/eclipse/capella/blob/master/doc/plugins/org.polarsys.capella.doc/html/Release%20note/API_1.4.x_to_5.x.mediawiki) - [Sirius](https://www.eclipse.org/sirius/doc/Release_Notes.html#sirius6.4.1) - [Diffmerge](https://wiki.eclipse.org/EMF_DiffMerge/New_And_Noteworthy#v0.13.0))

### Main impacting changes for extension development from 1.4.x to 5.0.0
- File *.melodymodeller have been renamed to *.capella
- nsUri of metamodels have upgraded to 5.0.0
- Feature capella.rcp.feature has been renamed to capella.rcp (in target platform)
- Diffmerge API have slightly changed (mostly imports and rename of classes) (see [Diffmerge API](https://wiki.eclipse.org/EMF_DiffMerge/New_And_Noteworthy#v0.13.0)) and [Capella adaptation](https://github.com/eclipse/capella/pull/397/files))
