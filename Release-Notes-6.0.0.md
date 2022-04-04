## Release Plan

> **This release is not yet available. You can download a release candidate in the [Releases section](https://github.com/eclipse/capella/releases)**

> In comparison with the previous year main release, this version will also embed all the new shiny features and fixes from patch releases:
> - [Release-Notes of 5.1.0](https://github.com/eclipse/capella/wiki/Release-Notes-5.1.0)
> - [Release-Notes of 5.2.0](https://github.com/eclipse/capella/wiki/Release-Notes-5.2.0)

> All fixed issues can be retrieved here : [Fixed issues](https://github.com/eclipse/capella/milestone/33?closed=1)

### Images management

The selection of images from the workspace to change the style of an element in a diagram and richtext descriptions has been improved. The UI can now provide a preview of the images on the workspace by displaying them in a gallery based on the selected project or directory.

![image](https://user-images.githubusercontent.com/34767327/131121776-73715cb7-7ef5-445f-8a60-0ea81ad81442.png)

Additional details on how images are handled can be found on the [dedicated documentation page](https://github.com/eclipse/capella/blob/master/doc/plugins/org.polarsys.capella.ui.doc/html/02.%20Workbench%20Basics/2.3.%20Managing%20images.mediawiki).

[Special care](https://github.com/eclipse/capella/blob/master/doc/plugins/org.polarsys.capella.ui.doc/html/First%20steps%20with%20Capella/3.5.%20How%20to%20migrate%20Capella%20projects.mediawiki#special-attention-to-image-used-in-the-project) regarding project migration image management is also provided. Absolute related images are now copied inside the project during migration to ensure images can be properly reached.

### Diffmerge fine filters for Diagram changes

It is now possible to filter diagram changes using several new categories:

![image](https://user-images.githubusercontent.com/34767327/131121088-b76c5ba6-fbb9-4503-b1bf-b3d59708ef74.png)

### General

We benefit from many other changes contributed by the Eclipse community more details: ([4.20](https://www.eclipse.org/eclipse/news/4.20/), [4.19](https://www.eclipse.org/eclipse/news/4.19/), [4.18](https://www.eclipse.org/eclipse/news/4.18/), [4.17](https://www.eclipse.org/eclipse/news/4.17/)), among:

- Microsoft Edge integration
- More consistent UI theme

### Semantic Browser

#### Sorting order tool on the Semantic Browser

Default sorting order of elements in the Semantic Browser have been replaced by the order of creation of the elements instead of the lexicographic order that was previously applied.

![image](https://user-images.githubusercontent.com/1576016/161508257-4ef2cab2-1c39-4f97-be1f-b3afb2961d35.png)

The legacy Capella 5.x sorting order of elements can be applied back by selecting the new dedicated button ![image](https://user-images.githubusercontent.com/1576016/161507499-440e2d64-54a9-40c9-9828-f21770f02ff0.png) in the Semantic Browser view.

![image](https://user-images.githubusercontent.com/1576016/161508324-6d0d61ec-1f0b-4430-8cd8-c501a4b18cc1.png)

### Scenario diagrams updates

Modifications done on the Semantic Browser content ordering leads to a more convenient reading of the Messages contents of a Scenario.

Scenario diagrams Messages displayed in the Project Explorer and the Semantic Browser view have also been updated to reflect the true kind of the messages through their icons.

![image](https://user-images.githubusercontent.com/1576016/161521580-5e6436a0-55e4-44e5-b6c4-7233ad6d837d.png)

State fragments display in the Project explorer have been updated to reflect their related elements (functions or states) icon and name.

![image](https://user-images.githubusercontent.com/1576016/161515908-490ecbf4-5c6c-49e3-a761-aae1132a7b67.png)

Cancel and Arm Timer messages icons have been updated to distinguish them. The diagram tools icons reflect this change.

![image](https://user-images.githubusercontent.com/1576016/161518999-2b7bf045-b579-4c0c-add7-1f37f70cf571.png)
