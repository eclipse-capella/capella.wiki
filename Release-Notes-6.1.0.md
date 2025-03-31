## Release Notes

* All fixed issues can be retrieved here : [Fixed issues](https://github.com/eclipse/capella/milestone/35?closed=1)

* See also [Release-Notes-6.0.0](https://github.com/eclipse/capella/wiki/Release-Notes-6.0.0)

### Table of content

* [Display the last modification date of a diagram in a Title Block](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#display-the-last-modification-date-of-a-diagram-in-a-title-block)
* [Improvement of Diagram Layout Copy-Paste](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#improvement-of-diagram-layout-copy-paste)
* [The paste format function has been updated to allow relative positioning of elements](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#the-paste-format-function-has-been-updated-to-allow-relative-positioning-of-elements)
* [Creation of Physical Links and Component Exchanges on same component](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#creation-of-physical-links-and-component-exchanges-on-same-component)
* [New filters in Capella Project Explorer](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#new-filters-in-capella-project-explorer)
* [Tree Filters are now consistent across the views](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#tree-filters-are-now-consistent-across-the-views)
* [New diagram filters to display FE with Exchange Item label in xAB diagram as in xDFB Diagram](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#new-diagram-filters-to-display-fe-with-exchange-item-label-in-xab-diagram-as-in-xdfb-diagram)
* [Functional Exchange looping on the same function](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#functional-exchange-looping-on-the-same-function)
* [Scenario initialization: EIs of Functional Chain/Operational Process Involvement links are propagated to convoyed EIs of generated Sequence Messages](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#scenario-initialization-eis-of-functional-chainoperational-process-involvement-links-are-propagated-to-convoyed-eis-of-generated-sequence-messages)
* [Semantic Browser improvement to show external references (Scenario or Functional Chain) for quick analysis & access](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#semantic-browser-improvement-to-show-external-references-scenario-or-functional-chain-for-quick-analysis--access)
* [Quick access to open/create Diagram by double clicking on Scenarios & its Interaction Use or Functional Chain & its Functional Chain Reference or Operational Process or Physical Path](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#quick-access-to-opencreate-diagram-by-double-clicking-on-scenarios--its-interaction-use-or-functional-chain--its-functional-chain-reference-or-operational-process-or-physical-path)
* [Outline view available in default Capella perspective](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#outline-view-available-in-default-capella-perspective)
* [Expert tab and Semantic tab in Properties Views have been hidden by default](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#expert-tab-and-semantic-tab-in-properties-views-have-been-hidden-by-default)
* [Capella Copy As](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#capella-copy-as)
* [Improvement of validation rules for hyperlinks referenced in richtext descriptions](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#improvement-of-validation-rules-for-hyperlinks-referenced-in-richtext-descriptions)
* [Select all elements involved in a specific REC or RPL](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#select-all-elements-involved-in-a-specific-rec-or-rpl)
* [Copy-pasting the layout of Functional Chains between diagrams (that are displaying a chain) is now allowed.](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#copy-pasting-the-layout-of-functional-chains-between-diagrams-that-are-displaying-a-chain-is-now-allowed)
* [Copy-paste toolbar buttons improvements](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#copy-paste-toolbar-buttons-improvements)
* ['Distribute' and 'Align' actions applicable for edge labels](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#distribute-and-align-actions-applicable-for-edge-labels)
* [Provide a way to dynamically store Eclipse project references in order to display Capella project dependencies](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#provide-a-way-to-dynamically-store-eclipse-project-references-in-order-to-display-capella-project-dependencies)
* [Notes API compatibility issue](https://github.com/eclipse/capella/wiki/Release-Notes-6.1.0#notes-api-changes-for-61)


## Display the last modification date of a diagram in a Title Block

Adding a Title Block in a Capella diagram will provide information related to the name of the diagram, last modification date, summary and description.

The last modification date is available as an AQL query that you can reuse or custom through preferences.

![image](https://user-images.githubusercontent.com/34767327/205006307-62c26584-1799-4c62-92e6-215b8480c22d.png)

The date format can be customized from the "Preference menu > Capella > Diagram".

![image](https://user-images.githubusercontent.com/34767327/205006348-056df9ab-391d-42ec-8443-deb2aa124864.png)

![image](https://user-images.githubusercontent.com/34767327/205006172-418eb65d-4f6d-4b1e-a625-bfc68127eb7d.png)


## Improvement of Diagram Layout Copy-Paste 

Extended capability of copying and pasting format to cover individual selection. 
Previously, the copying and pasting of format was performed on a global level without the option to choose specific elements.

This has changed and the capability has been extended to allow users to style only the selected model elements, by using the 'Edit' item from the contextual menu or using upper Diagram toolbar.

Applying the paste format on that selection will not impact the others, providing the ability to the user to edit elements individually and master impacts, rather than being limited to a global edit and manual arrangements.

![image](https://user-images.githubusercontent.com/34767327/225617064-17037299-b87d-48a3-afd7-34bdbfd49b4f.png)

## The paste format function has been updated to allow relative positioning of elements

The functionality of pasting the format offered the ability to edit the elements based on the copied style, but in an absolute mode, meaning that the new coordinates of the target would be the same as the coordinates from the source.

Now it is possible for the user to choose between two types of pasting, Similar locations in absolute coordinates and Optimized locations by group. This choice is made from the following window:

![image](https://user-images.githubusercontent.com/34767327/225617136-c8fb46cf-b666-4f3b-b5e5-55317cb5b7c6.png)


To exemplify the layout pasting we will consider a simple example. The first image below represents the source layout, meaning the one that from which we will copy the layout and the second image represents the target layout, the one where we will paste the copied layout.

![image](https://user-images.githubusercontent.com/34767327/225617217-f66296ac-31d2-4fa9-a8e6-de6cace25afd.png)

We copied 'Remote Control SW' Component and the functions inside it.

The option Similar locations in absolute coordinates corresponds to the previous implementation. The elements are positioned at the same coordinates as in the source layout, as seen below and a scroll bar appears on the parent element 'Passenger Remote Control'.

![image](https://user-images.githubusercontent.com/34767327/225617313-d3dac33a-f642-4f51-b1b9-f375578be5cc.png)

The second option, Optimized locations by group, applies the layout relative to the current positions of the selected elements in the target layout, as seen below.

![image](https://user-images.githubusercontent.com/34767327/225617404-c50448aa-8335-414a-a57c-8093103015aa.png)

Relative positioning of elements facilitates also the REC/RPL mechanism to instantiate a selection multiple times, but keeping the relative position of the RPL.

We will illustrate a simple case, with only one REPLICA: 

Before pasting the format, the diagram in which is inserted a replica is looking like below: 

![image](https://user-images.githubusercontent.com/34767327/225617456-3610b28e-febd-4006-af5e-9d7ab08bcc77.png)


After pasting using 'Similar locations in absolute coordinates', the previous created layout in the diagram is broken. The rearranging becomes even harder when there are multiple instances.

![image](https://user-images.githubusercontent.com/34767327/225617501-0bc84467-d821-471c-856d-259138206ed0.png)

Pasting using 'optimized locations by group' mode resolve this issue, because the relative positions are kept.

![image](https://user-images.githubusercontent.com/34767327/225617540-f11271aa-45a0-49f8-8767-81f39d0c0ec9.png)

## Creation of Physical Links and Component Exchanges on same component

From Capella 6.1, Physical Links can be created between two ports on the same Node and also between a port and the container component through related palette tool, same for Components exchanges.

Multiple Component Exchanges/ Physical Links for the same pins/ports are supported now.

![image](https://user-images.githubusercontent.com/34767327/205049489-5598c10a-6c52-4ce1-8d75-9becad28a49f.png)


## New filters in Capella Project Explorer

New filters are provided in both Project Explorer tree and commit history view to reduce the size and complexity of displayed elements:

* Physical Path
* Functional Chain
* Operational Process
* Communication Links (HIDDEN BY DEFAULT, like interface use etc ...)
* Functional Exchange Categories
* Component Exchange Categories
* Physical Link Categories

## Tree Filters are now consistent across the views 

The semantic filters available on Trees (Transition wizard, Project Explorer, Commit History, REC/RPL), are now commonalized and available everywhere. (including the other diffmerge uses like model comparisons, Transition, REC/RPL, Requirement viewpoint, Project Explorer and Commit History)

Actors, Capabilities, Components, Data, Deployment Links, Exchange Items, Allocations (Function, Functional Exchanges, Component Exchanges), Functions, Generalizations, Interfaces, Property Values, Modes / States, Viewpoint elements.

![image](https://user-images.githubusercontent.com/34767327/205047737-2226fe17-44a6-4af6-8212-168a9b669441.png)
![image](https://user-images.githubusercontent.com/34767327/205047795-634ac739-ad90-461f-9c8d-a45a231be8aa.png)


## New diagram filters to display FE with Exchange Item label in xAB diagram as in xDFB Diagram
![image](https://user-images.githubusercontent.com/34767327/205005806-3d2d135b-78dc-403f-a680-d0aa663a6a35.png)

## Functional Exchange looping on the same function

A new validation rule DCOM_23 has been added to identify Functional Exchanges that are created on the same Function and loops on it, and some quickfixes to fix the model.

![image](https://user-images.githubusercontent.com/34767327/205005859-b154324d-199a-4067-a42f-fcaaf6f65ed0.png)

## Scenario initialization: EIs of Functional Chain/Operational Process Involvement links are propagated to convoyed EIs of generated Sequence Messages

Transition of Functional Chain/Operation Process to Functional/Operational Activity Scenario Initialization initialize exchange items convoyed EIs by generated Sequence Messages

from those referenced in original Functional Chain/Operational Process Involvement links.

![image](https://user-images.githubusercontent.com/34767327/205048231-d1ab5469-a7fd-4d8d-a507-71e50eda8f09.png)

A new validation rule DCOM_24 (warning) detects upper Sequence Messages with no convoyed EI compared to invoked FE/CE/Interaction/CM with some EIs, and a quickfix to edit it or synchronise it with all EIs.

## Semantic Browser improvement to show external references (Scenario or Functional Chain) for quick analysis & access

New Semantic Browser queries were added to display recursively "External Referenced Functional Chains" or Operation Processes, "External Referenced Scenarios" on Capabilities and Functional Chains  or Operation Processes

![image](https://user-images.githubusercontent.com/34767327/205005944-daff39a4-296e-4880-93c4-984232385b74.png)

Some more Semantic Browser information clicking on the blank of the Scenario diagram, i.e. related queries available on Scenario, and same for Functional Chains diagrams
![image](https://user-images.githubusercontent.com/34767327/205005990-eaf77b61-fecb-49d6-ad39-73164072acf0.png)


## Quick access to open/create Diagram by double clicking on Scenarios & its Interaction Use or Functional Chain & its Functional Chain Reference or Operational Process or Physical Path

For some Capella elements closely linked to their Diagrams (i.e. Scenarios, Interaction Use, Functional Chain, Functional Chain Reference, Operational Process, Physical Path), double clicks on it  in all views/explorers/editors will directly open related diagram or propose to select the suitable one, or to create one in case it does not exist. From Capella 6.1, it will be the default behaviour to ease the daily usage and exploration of that elements.

Notes:

if "Navigate to related diagrams on double click" preference in Capella/Diagram is unchecked, double clicking on upper elements will open the Properties dialog, as usual.
![image](https://user-images.githubusercontent.com/34767327/205006151-8ac6d8f5-812b-421c-88e5-0423cb83ca09.png)

From Capella 6.1, a new right click contextual menu "Show in Properties dialog" is available to open related Properties as a dialog on all cases.
![image](https://user-images.githubusercontent.com/34767327/225616304-72718282-7310-4e07-bf83-b15fcb7b162c.png)

## Outline view available in default Capella perspective

From Capella 6.1, default Capella perspective includes Outline view to ease and faster navigation in big diagrams. 

![image](https://user-images.githubusercontent.com/34767327/213450846-ce955899-7443-4d23-90bd-d0b0572de496.png)

This Outline is also compatible on Linux and Mac OS (regression fixed), and with better performance.

Notes:

* an Eclipse parameter is also available in case of performance issues on big models in order to remove by default this Outline view in all Capella clients.
* Legacy Fast Linker view is removed from Capella Perspective by default, but still available in Eclipse views enabling its capability in through Preferences (Window/Preferences-General/Capabilities-Capella Tools/Fast Linker).

The context menu in the outline tab was improved to be consistent with the ones available in all other Capella views (eg Project Explorer, Diagram Editor, ...):

Now the user can use functionalities like Show in Semantic Browser, Copy or Delete by right-clicking on the element directly in the outline tab.

![image](https://user-images.githubusercontent.com/34767327/213451006-76f9b76f-8672-418f-b383-2293f9750746.png)

## Expert tab and Semantic tab in Properties Views have been hidden by default
The Expert tab and Semantic tab in Properties Views have been hidden by default in order to avoid technical modification which may downgrade the quality of your design.

You can made them visible by checking related capability in through Preferences (Window/Preferences-General/Capabilities/Capella Advanced Modeling/Expert/Semantic Properties

![image](https://user-images.githubusercontent.com/34767327/225616547-206e8627-26f0-48b8-902c-2fb141e10626.png)


## Capella Copy As 
Capella Copy As menus have been reorganised and simplified. It handles multiple selection and to work from the Diagram viewer, the Semantic Browser and the Project Explorer.

It has been also improved by adding a new action, Copy Unique Identifier which can be useful to find quickly a specific element selected in Capella and researched for instance in Xplore or any other tool handling Capella IDs.

![image](https://user-images.githubusercontent.com/34767327/225616670-1287da38-0b2b-49d3-9d9b-af6ec4298269.png)

On Diagram, Capella right click menus have been improved with some icons to be find category or FC/PP creation tools, and also with powerful REC/RPL select elements.

In order to ease the access to Viewpoint Manager view and facilite viewpoint activation for instance (e.g. enabling Darc Viewpoint), the Viewpoint Manager view is now proposed by default. 

Have a look in the list of promoted views in Capella Perspective at Eclipse Window/Show views:

* Viewpoint Manager view
* Outline view
* Properties view

![image](https://user-images.githubusercontent.com/34767327/225616781-f4b549a8-e13a-49fd-9548-19a030f9993a.png)

## Improvement of validation rules for hyperlinks referenced in richtext descriptions

Hyperlinks validation/Quickfixes in rich text description of model elements or diagram elements have been enhanced to better detect and fix hyperlinks issues.

The rules that have been updated are I_22, I_23 , I_47 , I_46.


**I_22**, which ensures that names of hyperlinks towards capella model or diagram elements are up to date, is now enabled by default and provide an information warning for every outdated hyperlink.
In the previous version, a generic message was raised for all of them and a quickfix was available to fix all of them once, without the option of addressing them individually.
From 6.1, the quickfix can be used for each hyperlink issue inside model or diagram element rich text, and also all of them at once by using quickfix all similar.



**I_23**, which ensures that hyperlinks towards non existing capella model elements or diagram are removed from the description or converted to text, is now activated by default, as I_22.
It displays errors specific to each compromised hyperlink separately and the quickfixes can be done for each or all at once too. It provides 4 different quickfixes:

* Convert missing hyperlink to text from rich text description
* Remove missing hyperlink from rich text description
* Select a new Model element
* Select a new Diagram element


Note: form 6.1, **I_47 ** have been also improved with a new quickfix "Remove missing image from rich text description" to be manage missing image, like hyperlinks.

## Select all elements involved in a specific REC or RPL

From Capella 6.1, it is also easy to select all elements involved in a specific REC or RPL using the dedicated Capella Select menu on a diagram. This feature facilitates copying or pasting the layout:

![image](https://user-images.githubusercontent.com/34767327/225617587-c231fb4f-7bb4-4c74-97fe-e43ba2476aaf.png)

## Copy-pasting the layout of Functional Chains between diagrams (that are displaying a chain) is now allowed.

In the previous versions, Capella had limitations on copying a Functional Chain and pasting it into another diagram.
However, as of Capella 6.1, this ability to copy and paste a Functional Chain is now available in all diagrams of types xFCD, xAB, and xDFB.

For a better understanding, we will use the following example from the In-Flight Entertainment System model:
Starting from two Functional Chain Descriptions, both containing the same Functional Chain: "PFC AND", we want to copy the layout from "[PFCD] PFC AND" and paste it in the "[PFCD] PFC of PFCs".

![image](https://user-images.githubusercontent.com/34767327/225617704-dea52476-f387-4be0-82af-99175ec3b7cb.png)



![image](https://user-images.githubusercontent.com/34767327/225617735-4e31319e-317d-45e1-88fe-16d76054f6ce.png)

Previously, clicking the paste button didn't have any effect, but with the new enhancements, the outcome will be as follows:

![image](https://user-images.githubusercontent.com/34767327/225617787-f81bc9ee-f825-4a35-9ae5-b79f49a47182.png)

_Currently, there is still a limitation when attempting to paste from a diagram in which the 'Functional Exchange' has ports to another diagram where it does not have: the layout of the Functional Exchange will not be preserved (for example, from a xAB to a xFC)._

## Copy-paste toolbar buttons improvements

Previously, the 'Copy' button was visible only when at least an element was selected. Now it is always visible on the toolbar, even when no elements are selected in the diagram.

It comes with a useful tooltip that reads "Copy the format of the whole diagram". This improvement eliminates the need to first select an element before accessing the copy function or to select all the elements in the diagram to copy the whole format.

When one or more elements are selected, the button's tooltip becomes 'Copy the format of the selected diagram elements'.


Contrary to the 'Copy' button, the 'Paste' action was visible in the toolbar only when the diagram was selected. As soon as at least one element was selected, the Paste actions were no longer visible.
This behavior was improved to display now a drop-down menu with the helpful tooltip 'Paste the current recorded format (layout and style) to the selected diagram'. If there's nothing in the paste cache, the menu will be disabled by default.
When at least one element is selected, drop-down menu will have three paste actions for pasting the current recorded format to the selected elements.


## 'Distribute' and 'Align' actions applicable for edge labels

Previously, the 'Distribute' and 'Align' actions were only applicable to nodes, but with the new updates in Capella 6.1, the edge labels can also be aligned to the left, center, or right.

These actions can be performed using the toolbar menu, the contextual menu, or the Eclipse menu.

![image](https://user-images.githubusercontent.com/34767327/225617931-78f49652-963a-4545-aab0-cad726fe43d8.png)


![image](https://user-images.githubusercontent.com/34767327/225617951-fc3c0cc5-f52b-48f5-a805-d15cf9e3a4be.png)


Additionally, the edge labels can now be rearranged using the 'Distribute' actions, which are accessible in the same three ways as the Align actions: from the toolbar, the contextual menu, or the Eclipse menu.

![image](https://user-images.githubusercontent.com/34767327/225618000-62b60037-0c76-4292-a539-d8b3063d99e3.png)


## Provide a way to dynamically store Eclipse project references in order to display Capella project dependencies


A Capella project can reference Capella Library projects (and recursively) and any Eclipse projects as image storage from Capella 6.

Capella 6.1 provides a way to dynamically store these references and an API to acquire them (used for instance by its Orchestra Connector 6.1). 

These project dependencies can be viewed in "Properties > Sirius Session Details" 

Potential changes/dependency désynchronisations can be reloaded by pressing the "Update images project dependencies" button, as seen below, and updated using Capella image validation rules if it is required (see rules Model Validation/Constraints/Capella/Integrity/I_46 and I_47).

![image](https://user-images.githubusercontent.com/34767327/225618096-070d5462-f343-4e37-b259-bfcdc2674ccc.png)

## Notes API Changes for 6.1

On 6.1, an API breakage occured on several methods: [#2607](https://github.com/eclipse/capella/issues/2607)
- `SystemEngineeringExt.getSystemEngineering(CapellaElement)` changed to SystemEngineeringExt.getSystemEngineering(ExtensibleElement)
- `IRootQueries.getProject(ModelElement) to (ExtensibleElement)`
- `IRootQueries.getSystemEngineering(ModelElement) to (ExtensibleElement)`

If your extension was using these helpers, a rebuild of your addon will be necessary to make it work on 6.1. (There is no compilation issues as ExtensibleElement is more generic than Capella/ModelElement, but a rebuild with 6.1 as target is still required)
Note that `IRootQueries.getProject` can be replaced by `ProjectExt.getProject(EObject)`
