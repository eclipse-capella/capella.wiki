## Release Plan

> **This release is not yet available. You can download a release candidate in the [Releases section](https://github.com/eclipse/capella/releases)**

> In comparison with the previous year main release, this version will also embed all the new shiny features and fixes from patch releases:
> - [Release-Notes of 5.1.0](https://github.com/eclipse/capella/wiki/Release-Notes-5.1.0)
> - [Release-Notes of 5.2.0](https://github.com/eclipse/capella/wiki/Release-Notes-5.2.0)

> All fixed issues can be retrieved here : [Fixed issues](https://github.com/eclipse/capella/milestone/33?closed=1)

### New way to manage/share images for diagrams and richtext descriptions

Before Capella 6, end-users have identified pain points using images, especially in a collaboration context:

Many workarounds and documented recommendations have been provided, still additional constraints for the end-users.
In another hand, images issues were difficult to identify and fix in order to support all use cases (Capella viewpoints, Capella addons and the Melody connectors).
From Capella 6, the tool reduces the list of image format supported (JPEG, JPG, PNG and SVG), images source location and clarify supported use cases:

In local projects, only workspace images are supported. 
In remote projects, only remote images are supported (except for image URLs): the provided UI allows end-user using shared images and update them if needed.
Note: By default, for remote projects, image upload does not work on image greater than 10 Mo unitary size, customisable setting

![image](https://user-images.githubusercontent.com/34767327/177117703-e3e587a1-d31b-4ea2-804e-c88ecc9e39a3.png)
![image](https://user-images.githubusercontent.com/34767327/177117727-63f5cced-5b06-4b19-989a-c0c865a123f8.png)

The **migration** of Capella projects made with previous version is also supported (from Capella 1.4 or Capella 5): images used in Sirius diagrams and descriptions are migrated towards supported use cases.

For local project, after migration, images are only stored in related Capella project/library or into an Eclipse project, and embedded image (64 base) are no more supported (i.e migrated too).

Additional **validation rules/quickfixes** on model elements and diagrams are also provided in order to assist image management/reorganisation during project life cycle. They allow detection and ease fixing the broken images.
![image](https://user-images.githubusercontent.com/34767327/177117933-a6d822ab-c2f1-473b-97a8-927ea33b51e6.png)

A new feature has been delivered, direct Image **Copy/Paste from clipboard into the rich text editor**.

### "Export diagram as image" capability have been improved for SVG

From Capella 6.0, improvements have been made to the quality of diagrams exported in SVG format.

"export diagram as image" as SVG embeds by default also all referenced SVG images in the diagram (e.g. Capella Capability SVG image or your own SVG image inserted in the diagram) into resulted SVG Diagram image, for better zooming quality in Capella or other Web application displaying Capella diagrams.


### Semantic browser improvement: sorting order

Default sorting order of elements in the Semantic Browser have been replaced by the order of creation of the elements instead of the lexicographic order that was previously applied

![image](https://user-images.githubusercontent.com/34767327/177118593-baadae69-441d-4b52-9447-b40a232eacf3.png)

The legacy Capella 5.x sorting order of elements can be applied back by selecting the new dedicated button image in the Semantic Browser view.

![image](https://user-images.githubusercontent.com/34767327/177118665-716901b4-7dd3-43c3-9455-db0cfd09f31b.png)


### Better icons provided for scenario diagrams

Modifications done on the Semantic Browser content ordering leads to a more convenient reading of the Messages contents of a Scenario.

Scenario diagrams Messages displayed in the Project Explorer and the Semantic Browser view have also been updated to reflect the true kind of the messages through their icons.

![image](https://user-images.githubusercontent.com/34767327/177118739-a537260d-4702-45ec-bb8e-0f3910fae377.png)


State fragments display in the Project explorer have been updated to reflect their related elements (functions or states) icon and name.

![image](https://user-images.githubusercontent.com/34767327/177118770-e4461222-4c10-49d2-8318-d47114962d55.png)

Cancel and Arm Timer messages icons have been updated to distinguish them. The diagram tools icons reflect this change.

![image](https://user-images.githubusercontent.com/34767327/177118802-2fdcb359-b3e4-400b-8be0-5ecffc5fbfd0.png)


### Title Block / Mode & State region selection by pressing CTRL
From Capella 6.0.0, the move is now authorized by clicking/moving a region with CTRL shortcut key pressed on Title Block & Mode & State., and not only clicking on its border when the mouse cursor is a cross with 4 arrows.


![image](https://user-images.githubusercontent.com/34767327/177118869-0b09728b-de75-4ec3-bda8-433a0a7cf4f4.png)

### Hide edge Label

From Capella 6, Edge labels can now be hidden each one separately from the others$

![image](https://user-images.githubusercontent.com/34767327/177118914-72571f48-ac8d-40a5-aeca-3030f44ec91a.png)

![image](https://user-images.githubusercontent.com/34767327/177118935-098ac03c-c25d-4d15-b10d-1c4597cbbfa2.png)

## Performance improvement

### The performances of the Semantic Browser are improved: the computation of categories content is more or less two time faster than Capella 5.2

No blinking selecting diagrams and elements inside, and a performance gain around 50% to update semantic browser content (Capella 5 vs Capella 6 in remote context)

### The Properties view are better managed modifying diagrams, to avoid temporally and unnecessary updates of all Eclipse views

* Drag and drop scenario with "Description" tab visible: Improvement of 24% (Capella 5 vs Capella 6 in remote context)
* Drag and drop scenario with "Semantic Browser" view visible: Improvement of 24,6% (Capella 5 vs Capella 6 in remote context)
* Edge re-connection scenario with "Semantic Browser" view visible: Improvement of 60,3% (Capella 5 vs Capella 6 in remote context)

### Improve diagram performance updates when many other non related diagrams are opened

Before Capella 6, all opened diagrams are notified and recompute their filters if an other diagram is modified and even if there is no semantic impact.


### Diffmerge fine filters for Diagram changes

It is now possible to filter diagram changes using several new categories:

![image](https://user-images.githubusercontent.com/34767327/131121088-b76c5ba6-fbb9-4503-b1bf-b3d59708ef74.png)

### General

We benefit from many other changes contributed by the Eclipse community more details: ([4.20](https://www.eclipse.org/eclipse/news/4.20/), [4.19](https://www.eclipse.org/eclipse/news/4.19/), [4.18](https://www.eclipse.org/eclipse/news/4.18/), [4.17](https://www.eclipse.org/eclipse/news/4.17/)), among:

- Microsoft Edge integration
- More consistent UI theme
