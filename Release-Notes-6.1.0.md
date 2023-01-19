### Release Plan

🪐 This release is not yet available. You can download a release candidate in the [Releases section](https://github.com/eclipse/capella/releases)
> All fixed issues can be retrieved here : [Fixed issues](https://github.com/eclipse/capella/milestone/35?closed=1)

## What's new

### Creation of Physical Links and Component Exchanges on same component

From Capella 6.1, Physical Links can be created between two ports on the same Node and also between a port and the container component through related palette tool, same for Components exchanges.

Multiple Component Exchanges/ Physical Links for the same pins/ports are supported now.

![image](https://user-images.githubusercontent.com/34767327/205049489-5598c10a-6c52-4ce1-8d75-9becad28a49f.png)


### New filters in Capella Project Explorer

New filters are provided in both Project Explorer tree and commit history view to reduce the size and complexity of displayed elements:

* Physical Path
* Functional Chain
* Operational Process
* Communication Links (HIDDEN BY DEFAULT, like interface use etc ...)
* Functional Exchange Categories
* Component Exchange Categories
* Physical Link Categories

### Tree Filters are now consistent across the views 

The semantic filters available on Trees (Transition wizard, Project Explorer, Commit History, REC/RPL), are now commonalized and available everywhere. (including the other diffmerge uses like model comparisons, Transition, REC/RPL, Requirement viewpoint, Project Explorer and Commit History)

Actors, Capabilities, Components, Data, Deployment Links, Exchange Items, Allocations (Function, Functional Exchanges, Component Exchanges), Functions, Generalizations, Interfaces, Property Values, Modes / States, Viewpoint elements.

![image](https://user-images.githubusercontent.com/34767327/205047737-2226fe17-44a6-4af6-8212-168a9b669441.png)
![image](https://user-images.githubusercontent.com/34767327/205047795-634ac739-ad90-461f-9c8d-a45a231be8aa.png)


### New diagram filters to display FE with Exchange Item label in xAB diagram as in xDFB Diagram
![image](https://user-images.githubusercontent.com/34767327/205005806-3d2d135b-78dc-403f-a680-d0aa663a6a35.png)

### Functional Exchange looping on the same function

A new validation rule DCOM_23 has been added to identify Functional Exchanges that are created on the same Function and loops on it, and some quickfixes to fix the model.

![image](https://user-images.githubusercontent.com/34767327/205005859-b154324d-199a-4067-a42f-fcaaf6f65ed0.png)

### Scenario initialization: EIs of Functional Chain/Operational Process Involvement links are propagated to convoyed EIs of generated Sequence Messages

Transition of Functional Chain/Operation Process to Functional/Operational Activity Scenario Initialization initialize exchange items convoyed EIs by generated Sequence Messages

from those referenced in original Functional Chain/Operational Process Involvement links.

![image](https://user-images.githubusercontent.com/34767327/205048231-d1ab5469-a7fd-4d8d-a507-71e50eda8f09.png)

A new validation rule DCOM_24 (warning) detects upper Sequence Messages with no convoyed EI compared to invoked FE/CE/Interaction/CM with some EIs, and a quickfix to edit it or synchronise it with all EIs.

### Semantic Browser improvement to show external references (Scenario or Functional Chain) for quick analysis & access

New Semantic Browser queries were added to display recursively "External Referenced Functional Chains" or Operation Processes, "External Referenced Scenarios" on Capabilities and Functional Chains  or Operation Processes

![image](https://user-images.githubusercontent.com/34767327/205005944-daff39a4-296e-4880-93c4-984232385b74.png)

Some more Semantic Browser information clicking on the blank of the Scenario diagram, i.e. related queries available on Scenario, and same for Functional Chains diagrams
![image](https://user-images.githubusercontent.com/34767327/205005990-eaf77b61-fecb-49d6-ad39-73164072acf0.png)


### Quick access to open/create Diagram by double clicking on Scenarios & its Interaction Use or Functional Chain & its Functional Chain Reference or Operational Process or Physical Path

For some Capella elements closely linked to their Diagrams (i.e. Scenarios, Interaction Use, Functional Chain, Functional Chain Reference, Operational Process, Physical Path), double clicks on it  in all views/explorers/editors will directly open related diagram or propose to select the suitable one, or to create one in case it does not exist. From Capella 6.1, it will be the default behaviour to ease the daily usage and exploration of that elements.

Notes:

if "Navigate to related diagrams on double click" preference in Capella/Diagram is unchecked, double clicking on upper elements will open the Properties dialog, as usual.
![image](https://user-images.githubusercontent.com/34767327/205006151-8ac6d8f5-812b-421c-88e5-0423cb83ca09.png)

From Capella 6.1, a new right click contextual menu "Show in Properties dialog" is available to open related Properties as a dialog on all cases.

### Outline view available in default Capella perspective

From Capella 6.1, default Capella perspective includes Outline view to ease and faster navigation in big diagrams. 

![image](https://user-images.githubusercontent.com/34767327/213450846-ce955899-7443-4d23-90bd-d0b0572de496.png)

This Outline is also compatible on Linux and Mac OS (regression fixed), and with better performance.

Notes:

* an Eclipse parameter is also available in case of performance issues on big models in order to remove by default this Outline view in all Capella clients.
* Legacy Fast Linker view is removed from Capella Perspective by default, but still available in Eclipse views enabling its capability in through Preferences (Window/Preferences-General/Capabilities-Capella Tools/Fast Linker).

The context menu in the outline tab was improved to be consistent with the ones available in all other Capella views (eg Project Explorer, Diagram Editor, ...):

Now the user can use functionalities like Show in Semantic Browser, Copy or Delete by right-clicking on the element directly in the outline tab.

![image](https://user-images.githubusercontent.com/34767327/213451006-76f9b76f-8672-418f-b383-2293f9750746.png)

### Display the last modification date of a diagram in a Title Block

Adding a Title Block in a Capella diagram will provide information related to the name of the diagram, last modification date, summary and description.

The last modification date is available as an AQL query that you can reuse or custom through preferences.

![image](https://user-images.githubusercontent.com/34767327/205006307-62c26584-1799-4c62-92e6-215b8480c22d.png)

The date format can be customized from the "Preference menu > Capella > Diagram".

![image](https://user-images.githubusercontent.com/34767327/205006348-056df9ab-391d-42ec-8443-deb2aa124864.png)

![image](https://user-images.githubusercontent.com/34767327/205006172-418eb65d-4f6d-4b1e-a625-bfc68127eb7d.png)


