## Release Plan
> **Note: This version is not yet released.** 
> (See [Roadmap](https://github.com/eclipse/capella/wiki/Roadmap) and [Release Plan](https://github.com/eclipse/capella/projects/3))

> All fixed issues can be retrieved here : [Fixed issues](https://github.com/eclipse/capella/milestone/32?closed=1)


### Contextual menus ("Delete", "Copy As", Diagram access) available in Semantic Browser, even in Interpreter view for better data exploitation

**New group "Copy As"** menu gathering customized copy facilities ("Copy Qualified Name", "Copy as Description Link" and "Copy as Text").

**Add menu on Semantic Browser and Interpreter views**

Some Capella contextual menus ("Delete", "Copy As", Diagram access, Show In) available in Semantic Browser, even in Interpreter view for better data exploration and navigation.

**Semantic Browser**:

* you can analyze, validate and delete some model elements, etc...
* You can also create new diagrams or existing one too.

![image](https://user-images.githubusercontent.com/34767327/116979351-2ab56d80-acc5-11eb-9de3-2d922638c662.png)
![image](https://user-images.githubusercontent.com/34767327/116979378-386af300-acc5-11eb-8bd9-cb52a0553b07.png)

**Interpreter View**

* You can run a query, and then, clean or analyse/navigate into your model

![image](https://user-images.githubusercontent.com/34767327/116980997-3e61d380-acc7-11eb-9379-0b095f37dea5.png)

### Semantic Browser new data queries 

![image](https://user-images.githubusercontent.com/34767327/116979494-5b95a280-acc5-11eb-8c35-442677315e8b.png)

**Example**
![image](https://user-images.githubusercontent.com/34767327/116979562-723bf980-acc5-11eb-9cf8-ab28de4da975.png)

### Physical Paths and Functional Chains colored pie icon and label customization 

Physical links and functional exchanges are colored as black if there are multiple physical paths or functional chains passing through. To help users better distinguish which physical paths or functional chains are involving in a physical link or a functional exchange, a pie icon with colors of physical paths/functional chains is displayed by default on the beginning and on the end of the physical link/functional exchange as shown in the following image.

![image](https://user-images.githubusercontent.com/34767327/116979634-87188d00-acc5-11eb-9422-206dfcc31eb5.png)

Users can also choose to display the name of involving physical paths/functional chains next to the pie icon

![image](https://user-images.githubusercontent.com/34767327/116979670-939ce580-acc5-11eb-9b66-13e587c10d78.png)

![image](https://user-images.githubusercontent.com/34767327/116979708-a1eb0180-acc5-11eb-850e-8e2cf1552b2b.png)

Besides, filters are also provided to hide the pie icon or the label of involving physical paths/functional chains according to user's need

**By default, only pies are displayed on new created diagrams (not labels).**

![image](https://user-images.githubusercontent.com/34767327/116979774-b202e100-acc5-11eb-8c47-ea08f0a80e04.png)

_Note: model migration of existing diagrams hides pies and related labels._

### Display of multi-branch physical path 

Physical paths can be composed in a way that there are many branches in the same physical path. For example, in the below image, if the physical path begins with PL 1, at PC 2 it is separated into 2 branches, either it can go to PC 3 via PL 2 or it can go to PC 4 via PL 3.

![image](https://user-images.githubusercontent.com/34767327/116979856-cc3cbf00-acc5-11eb-894d-c9a6647ef2cc.png)

There is no orientation in physical path, in other words, depending on which physical component the physical path begins with that we have a different way to interpret the physical path. For example, for the above image, we can also understand that the path begins with PC 3, via PL 2 it reaches PC 2 and then dispatches into PC 1 and PC 4 via PL 1 and PL 3 accordingly. Therefore, when displaying a physical path in diagrams, in case of having different ways to track a physical path, we illustrate all of them.

![image](https://user-images.githubusercontent.com/34767327/116979879-d363cd00-acc5-11eb-84da-0110b7f8f20c.png)

For example, in the above image, inside PC 2 there are 3 internal links that form the physical path. They allow the continuity of the physical path regardless of whatever way the physical path is interpreted.

**Internal link filters**

Two filters are provided to hide physical path internal links and functional chain internal links. For the same above example, if the "Hide Physical Path Internal Links" filter is applied, internal links related to the physical path "Physical Path 1" will be hidden in the diagram.

**By default, these Physical Path internal links are displayed.**

_Note: model migration of existing diagrams does not hide this internal links too._

![image](https://user-images.githubusercontent.com/34767327/116979936-ea0a2400-acc5-11eb-837d-3a2c6b9b8fab.png)



### Validation Rules to detect mixed States/Modes in the same State Machine

DWF_SM_16 (new , severity: error): This rule ensures that State Machines always have regions without mixed States/Modes.

### Validation Rules to detect mixed States/Modes in the same hierarchy

DWF_SM_06 (modified + quickfix, severity: error): This rule ensures that in the same hierarchy do not exist mixed States/Modes.

### Validation Rules to detect Constraint assignment and location problems 

Two new validation rules were introduced, in order to achieve a more consistent behavior when working with constraints. Each rule has a corresponding

quickfix as a way to fix the models containing constraints not properly assigned or located. There is no need to migrate the projects from previous versions,

as these validation rules and quickfixes help with correcting the existing constraint assignment and location issues. 

### Validation Rule to detect Constraint assignment problems

DWF_D_58 (new + quickfix, severity: warning): In monopart mode, this rule ensures that ConstrainedElements Value is not Part/PartDeploymentLink.

### Validation Rule to detect Constraint location problems

DWF_D_59 (new + quickfix, severity: warning): 

In monopart mode : This rule ensures that a constraint is not stored under and doesn't have ConstrainedElements values as a Part/PartDeploymentLink.
Exception : In EPBS Layer constraint's can be stored under Part

In multipart mode : This rule ensures that a constraint is not stored under PartDeploymentlink.
Exception : If first ConstraintElements value is container PartDeploymentlink or empty ConstraintElements value

_Diagram palette tools managing Constraints are also improved to better locate new constraints for components. _

### Improve Mode and State transitions 

When transition triggers are made with catching functional exchanges or exchange items they shall be transited in the next Capella layer.

When a function is inserted inside entry/exit/do on the n Capella layer it shall be transited in the n+1 layer.

Transition of StateMachine will transite Triggers, Effects from layer N to N+1.

![image](https://user-images.githubusercontent.com/34767327/116980177-36edfa80-acc6-11eb-8cb4-1e06dc440f1d.png)

Transition of StateMachine will transite Entry, Do activity and Exit from layer N to N+1.

![image](https://user-images.githubusercontent.com/34767327/116980285-584ee680-acc6-11eb-9d4c-fb65fb6c6f11.png)

Preference updated with tooltip

![image](https://user-images.githubusercontent.com/34767327/116980223-42d9bc80-acc6-11eb-887f-80d956fc0d4d.png)


### Node PC/Behavior PC contained and deployed inside the same Parent Component 

Added new validation rule to detect mixing of deployment and containment.

DWF_DC_44 (new + quickfix, severity: warning): This rule ensures that a Physical Component of nature NODE or BEHAVIOUR is not contained and deployed inside the same parent Component..


![image](https://user-images.githubusercontent.com/34767327/116980395-79173c00-acc6-11eb-8350-d89d4cf68f8f.png)


### Show/Hide component exchange or physical links display mapping improvement

If a component Node is deployed and also contained, it will not be displayed as 'rounded/deployed' if there is no other Node component deployed.

If a component Behavior is deployed and also contained, it will not be displayed as 'rounded/deployed' if there is no other Behavior component deployed.

### Close session to avoid corrupted model during the conflict resolving process with Git

In any case, the session must be closed before the conflict resolving step. This is because during this step, the model contains elements in conflict state, further actions on the session would make the model become completely corrupted. There are two new mechanisms implemented in Capella to make sure that the session is closed during this step:


* When a model is in conflict state, the session cannot be opened, a popup is displayed to inform users about resources being in conflict.

![image](https://user-images.githubusercontent.com/34767327/116980501-98ae6480-acc6-11eb-9cd0-40df80d0146a.png)

* An already opened session will automatically be closed if a concerning resource enters the conflict state (e.g. following a Git action).

![image](https://user-images.githubusercontent.com/34767327/116980537-a49a2680-acc6-11eb-8cf9-9048edd57816.png)

## Developper Changes
* [Changelog](https://github.com/eclipse/capella/compare/v5.0.0...v5.1.0)
* [Metamodel changes](https://github.com/eclipse/capella/blob/master/doc/plugins/org.polarsys.capella.doc/html/Release%20note/M2_1.4.x_to_5.x.mediawiki)
* API changes ([Capella](https://github.com/eclipse/capella/blob/master/doc/plugins/org.polarsys.capella.doc/html/Release%20note/API_1.4.x_to_5.x.mediawiki) - [Sirius](https://www.eclipse.org/sirius/doc/Release_Notes.html#sirius6.5.0) - [Diffmerge](https://wiki.eclipse.org/EMF_DiffMerge/New_And_Noteworthy#v0.13.1))
