# ![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj@2x.png) activity
Activity aims at completing the implementation of the UML Activity provided by the FunctionalArchitecture in order to make it fully supportable anytime.

## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractActivity*

An activity specifies the coordination of executions of subordinate behaviors, using a control and data flow model
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)



**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|isReadOnly|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|isSingleExecution|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|ownedEdges|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*||
|ownedGroups|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityGroup](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitygroup)|0..*||
|ownedNodes|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode)|0..*||
|*ownedStructuredNodes*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [StructuredActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-structuredactivitynode)|0..*|ownedGroups.filter(StructuredActivityNode)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractBehavior](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractbehavior))*
|Attribute|Type|Range|
|--|--|--|
|isControlOperator|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|ownedParameter|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractParameter](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractparameter)|0..*||
|ownedParameterSet|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractParameterSet](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractparameterset)|0..*||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *ExceptionHandler*

An exception handler is an element that specifies a body to execute in case the specified exception occurs during the
execution of the protected node
[source: UML superstructure specification v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)



**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|exceptionInput|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ObjectNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-objectnode)|1..1||
|exceptionTypes|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|1..*||
|handlerBody|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExecutableNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-executablenode)|1..1||
|protectedNode|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExecutableNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-executablenode)|1..1||


---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *ActivityGroup*

Activity groups are a generic grouping construct for nodes and edges. Nodes and edges can belong to more than one
group. They have no inherent semantics and can be used for various purposes. Subclasses of ActivityGroup may add
semantics.
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

Known Sub Types: ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Swimlane.gif) [Swimlane](https://github.com/eclipse/capella/wiki/Metamodel-oa#-swimlane),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [StructuredActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-structuredactivitynode)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|ownedEdges|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*||
|ownedNodes|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode)|0..*||
|subGroups|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityGroup](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitygroup)|0..*||
|superGroup|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityGroup](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitygroup)|0..1||


---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *InterruptibleActivityRegion*

An interruptible region contains activity nodes. When a token leaves an interruptible region via edges designated by the
region as interrupting edges, all tokens and behaviors in the region are terminated
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)



**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|interruptingEdges|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityGroup](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitygroup))*

|Reference|Type|Range|Value|
|--|--|--|--|
|ownedEdges|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*||
|ownedNodes|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode)|0..*||
|subGroups|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityGroup](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitygroup)|0..*||
|superGroup|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityGroup](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitygroup)|0..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) ObjectNodeOrderingKind

ObjectNodeOrderingKind is an enumeration indicating queuing order within a node
[source: UML superstructure v2.2]

Common Types: 




---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) ObjectNodeKind

specifies the type of behavior of the object node with respect to incoming data

Common Types: 




---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *ActivityEdge*

ActivityEdge is an abstract class for the connections along which tokens flow between activity nodes. It covers control
and data flow edges. Activity edges can control token flow
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

Known Sub Types: ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionalExchange.gif) [FunctionalExchange](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionalexchange),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ControlFlow](https://github.com/eclipse/capella/wiki/Metamodel-activity#-controlflow),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ObjectFlow](https://github.com/eclipse/capella/wiki/Metamodel-activity#-objectflow)

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|kindOfRate|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [RateKind](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-ratekind)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|guard|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||
|*inActivityPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|opposite(ActivityPartition.ownedEdges)|
|*inInterruptibleRegion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedEdges)|
|*inStructuredNode*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [StructuredActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-structuredactivitynode)|0..1|opposite(StructuredActivityNode.ownedEdges)|
|interrupts|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1||
|probability|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||
|rate|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||
|source|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode)|1..1||
|target|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode)|1..1||
|weight|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship))*

|Reference|Type|Range|Value|
|--|--|--|--|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *ControlFlow*

A control flow is an edge that starts an activity node after the previous one is finished
[Source : UML superstructure specification v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)




**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship))*
|Attribute|Type|Range|
|--|--|--|
|kindOfRate|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [RateKind](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-ratekind)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|guard|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||
|*inActivityPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|opposite(ActivityPartition.ownedEdges)|
|*inInterruptibleRegion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedEdges)|
|*inStructuredNode*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [StructuredActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-structuredactivitynode)|0..1|opposite(StructuredActivityNode.ownedEdges)|
|interrupts|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1||
|probability|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||
|rate|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||
|source|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode)|1..1||
|target|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode)|1..1||
|weight|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *ObjectFlow*

An object flow models the flow of values to or from object nodes
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

Known Sub Types: ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionalExchange.gif) [FunctionalExchange](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionalexchange)

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|isMulticast|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|isMultireceive|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|selection|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractBehavior](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractbehavior)|0..1||
|transformation|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractBehavior](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractbehavior)|0..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship))*
|Attribute|Type|Range|
|--|--|--|
|kindOfRate|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [RateKind](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-ratekind)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|guard|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||
|*inActivityPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|opposite(ActivityPartition.ownedEdges)|
|*inInterruptibleRegion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedEdges)|
|*inStructuredNode*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [StructuredActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-structuredactivitynode)|0..1|opposite(StructuredActivityNode.ownedEdges)|
|interrupts|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1||
|probability|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||
|rate|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||
|source|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode)|1..1||
|target|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode)|1..1||
|weight|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *ActivityPartition*

An activity partition is a kind of activity group for identifying actions that have some characteristic in common.
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement)

Known Sub Types: ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Swimlane.gif) [Swimlane](https://github.com/eclipse/capella/wiki/Metamodel-oa#-swimlane)

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|isDimension|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|isExternal|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|representedElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||
|*subPartitions*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..*|subGroups.filter(ActivityPartition)|
|*superPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|superGroup.filter(ActivityPartition)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityGroup](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitygroup))*

|Reference|Type|Range|Value|
|--|--|--|--|
|ownedEdges|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*||
|ownedNodes|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode)|0..*||
|subGroups|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityGroup](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitygroup)|0..*||
|superGroup|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityGroup](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitygroup)|0..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *ActivityExchange*

Interactions between Ports to support Functions, (e.g. Exchanges can be composed of system data, events, analogic signals...).
Exchanges are a refinement of the interfaces requirements identified through behavioral modeling, and expressed through Functions.
Hence any Function may identify a series of  Exchanges to fully transfer the required element

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

Known Sub Types: ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchange.gif) [ComponentExchange](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchange),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationMean.gif) [CommunicationMean](https://github.com/eclipse/capella/wiki/Metamodel-oa#-communicationmean)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*realizingActivityFlows*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|realizations.filter(ActivityEdge)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship))*

|Reference|Type|Range|Value|
|--|--|--|--|
|convoyedInformations|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractExchangeItem](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractexchangeitem)|0..*||
|realizations|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship)|0..*||
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||
|source|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InformationsExchanger](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-informationsexchanger)|1..1||
|target|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InformationsExchanger](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-informationsexchanger)|1..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *ActivityNode*

An activity node is an abstract class for the steps of an activity. It covers executable nodes, control nodes, and object
nodes.
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

Known Sub Types: ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemFunction.gif) [SystemFunction](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemfunction),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionInputPort.gif) [FunctionInputPort](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functioninputport),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionOutputPort.gif) [FunctionOutputPort](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionoutputport),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/LogicalFunction.gif) [LogicalFunction](https://github.com/eclipse/capella/wiki/Metamodel-la#-logicalfunction),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/OperationalActivity.gif) [OperationalActivity](https://github.com/eclipse/capella/wiki/Metamodel-oa#-operationalactivity),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalFunction.gif) [PhysicalFunction](https://github.com/eclipse/capella/wiki/Metamodel-pa#-physicalfunction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExecutableNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-executablenode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [StructuredActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-structuredactivitynode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-abstractaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AcceptEventAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-accepteventaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvocationAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-invocationaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [SendSignalAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-sendsignalaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CallAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-callaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CallBehaviorAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-callbehavioraction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ObjectNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-objectnode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Pin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-pin),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-inputpin),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValuePin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-valuepin),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [OutputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-outputpin)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*inActivityPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|opposite(ActivityPartition.ownedNodes)|
|*incoming*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|*inInterruptibleRegion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|*inStructuredNode*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|*outgoing*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|


---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *ExecutableNode*

An executable node is an abstract class for activity nodes that may be executed. It is used as an attachment point for
exception handlers.
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

Known Sub Types: ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemFunction.gif) [SystemFunction](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemfunction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/LogicalFunction.gif) [LogicalFunction](https://github.com/eclipse/capella/wiki/Metamodel-la#-logicalfunction),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/OperationalActivity.gif) [OperationalActivity](https://github.com/eclipse/capella/wiki/Metamodel-oa#-operationalactivity),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalFunction.gif) [PhysicalFunction](https://github.com/eclipse/capella/wiki/Metamodel-pa#-physicalfunction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [StructuredActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-structuredactivitynode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-abstractaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AcceptEventAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-accepteventaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvocationAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-invocationaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [SendSignalAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-sendsignalaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CallAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-callaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CallBehaviorAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-callbehavioraction)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|ownedHandlers|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExceptionHandler](https://github.com/eclipse/capella/wiki/Metamodel-activity#-exceptionhandler)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*inActivityPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|opposite(ActivityPartition.ownedNodes)|
|*incoming*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|*inInterruptibleRegion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|*inStructuredNode*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|*outgoing*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *StructuredActivityNode*

A structured activity node represents a structured portion of the activity that is not shared with any other structured node,
except for nesting
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement)




**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityGroup](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitygroup),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-abstractaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExecutableNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-executablenode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode))*

|Reference|Type|Range|Value|
|--|--|--|--|
|context|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||
|*inActivityPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|opposite(ActivityPartition.ownedNodes)|
|*incoming*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|*inInterruptibleRegion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|inputs|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-inputpin)|0..*||
|*inStructuredNode*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|localPostcondition|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..1||
|localPrecondition|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..1||
|*outgoing*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|outputs|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [OutputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-outputpin)|0..*||
|ownedEdges|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*||
|ownedHandlers|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExceptionHandler](https://github.com/eclipse/capella/wiki/Metamodel-activity#-exceptionhandler)|0..*||
|ownedNodes|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode)|0..*||
|subGroups|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityGroup](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitygroup)|0..*||
|superGroup|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityGroup](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitygroup)|0..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractAction*

An Action is a named element that is the fundamental unit of executable functionality. The execution of an action
represents some transformation or processing in the modeled system, be it a computer system or otherwise
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

Known Sub Types: ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemFunction.gif) [SystemFunction](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemfunction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/LogicalFunction.gif) [LogicalFunction](https://github.com/eclipse/capella/wiki/Metamodel-la#-logicalfunction),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/OperationalActivity.gif) [OperationalActivity](https://github.com/eclipse/capella/wiki/Metamodel-oa#-operationalactivity),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalFunction.gif) [PhysicalFunction](https://github.com/eclipse/capella/wiki/Metamodel-pa#-physicalfunction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [StructuredActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-structuredactivitynode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AcceptEventAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-accepteventaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvocationAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-invocationaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [SendSignalAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-sendsignalaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CallAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-callaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CallBehaviorAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-callbehavioraction)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|context|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||
|inputs|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-inputpin)|0..*||
|localPostcondition|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..1||
|localPrecondition|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..1||
|outputs|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [OutputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-outputpin)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExecutableNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-executablenode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*inActivityPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|opposite(ActivityPartition.ownedNodes)|
|*incoming*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|*inInterruptibleRegion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|*inStructuredNode*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|*outgoing*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|ownedHandlers|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExceptionHandler](https://github.com/eclipse/capella/wiki/Metamodel-activity#-exceptionhandler)|0..*||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AcceptEventAction*

AcceptEventAction is an action that waits for the occurrence of an event meeting specified condition
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)



**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|isUnmarshall|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|result|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [OutputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-outputpin)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-abstractaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExecutableNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-executablenode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode))*

|Reference|Type|Range|Value|
|--|--|--|--|
|context|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||
|*inActivityPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|opposite(ActivityPartition.ownedNodes)|
|*incoming*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|*inInterruptibleRegion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|inputs|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-inputpin)|0..*||
|*inStructuredNode*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|localPostcondition|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..1||
|localPrecondition|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..1||
|*outgoing*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|outputs|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [OutputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-outputpin)|0..*||
|ownedHandlers|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExceptionHandler](https://github.com/eclipse/capella/wiki/Metamodel-activity#-exceptionhandler)|0..*||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *InvocationAction*

In addition to targeting an object, invocation actions can also invoke behavioral features on ports from where the
invocation requests are routed onwards on links deriving from attached connectors. Invocation actions may also be sent to
a target via a given port, either on the sending object or on another object.
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

Known Sub Types: ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemFunction.gif) [SystemFunction](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemfunction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/LogicalFunction.gif) [LogicalFunction](https://github.com/eclipse/capella/wiki/Metamodel-la#-logicalfunction),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/OperationalActivity.gif) [OperationalActivity](https://github.com/eclipse/capella/wiki/Metamodel-oa#-operationalactivity),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalFunction.gif) [PhysicalFunction](https://github.com/eclipse/capella/wiki/Metamodel-pa#-physicalfunction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [SendSignalAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-sendsignalaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CallAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-callaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CallBehaviorAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-callbehavioraction)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|arguments|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-inputpin)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-abstractaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExecutableNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-executablenode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode))*

|Reference|Type|Range|Value|
|--|--|--|--|
|context|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||
|*inActivityPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|opposite(ActivityPartition.ownedNodes)|
|*incoming*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|*inInterruptibleRegion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|inputs|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-inputpin)|0..*||
|*inStructuredNode*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|localPostcondition|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..1||
|localPrecondition|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..1||
|*outgoing*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|outputs|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [OutputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-outputpin)|0..*||
|ownedHandlers|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExceptionHandler](https://github.com/eclipse/capella/wiki/Metamodel-activity#-exceptionhandler)|0..*||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *SendSignalAction*

SendSignalAction is an action that creates a signal instance from its inputs, and transmits it to the target object, where it
may cause the firing of a state machine transition or the execution of an activity. The argument values are available to the
execution of associated behaviors. The requestor continues execution immediately. Any reply message is ignored and is
not transmitted to the requestor. If the input is already a signal instance, use SendObjectAction
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)



**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|signal|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractSignal](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractsignal)|1..1||
|target|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-inputpin)|1..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvocationAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-invocationaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-abstractaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExecutableNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-executablenode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode))*

|Reference|Type|Range|Value|
|--|--|--|--|
|arguments|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-inputpin)|0..*||
|context|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||
|*inActivityPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|opposite(ActivityPartition.ownedNodes)|
|*incoming*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|*inInterruptibleRegion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|inputs|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-inputpin)|0..*||
|*inStructuredNode*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|localPostcondition|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..1||
|localPrecondition|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..1||
|*outgoing*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|outputs|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [OutputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-outputpin)|0..*||
|ownedHandlers|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExceptionHandler](https://github.com/eclipse/capella/wiki/Metamodel-activity#-exceptionhandler)|0..*||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *CallAction*

CallAction is an abstract class for actions that invoke behavior and receive return values
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

Known Sub Types: ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemFunction.gif) [SystemFunction](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemfunction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/LogicalFunction.gif) [LogicalFunction](https://github.com/eclipse/capella/wiki/Metamodel-la#-logicalfunction),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/OperationalActivity.gif) [OperationalActivity](https://github.com/eclipse/capella/wiki/Metamodel-oa#-operationalactivity),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalFunction.gif) [PhysicalFunction](https://github.com/eclipse/capella/wiki/Metamodel-pa#-physicalfunction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CallBehaviorAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-callbehavioraction)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|results|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [OutputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-outputpin)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvocationAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-invocationaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-abstractaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExecutableNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-executablenode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode))*

|Reference|Type|Range|Value|
|--|--|--|--|
|arguments|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-inputpin)|0..*||
|context|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||
|*inActivityPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|opposite(ActivityPartition.ownedNodes)|
|*incoming*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|*inInterruptibleRegion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|inputs|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-inputpin)|0..*||
|*inStructuredNode*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|localPostcondition|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..1||
|localPrecondition|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..1||
|*outgoing*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|outputs|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [OutputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-outputpin)|0..*||
|ownedHandlers|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExceptionHandler](https://github.com/eclipse/capella/wiki/Metamodel-activity#-exceptionhandler)|0..*||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *CallBehaviorAction*

CallBehaviorAction is a call action that invokes a behavior directly rather than invoking a behavioral feature that, in turn,
results in the invocation of that behavior. The argument values of the action are available to the execution of the invoked
behavior. For synchronous calls the execution of the call behavior action waits until the execution of the invoked behavior
completes and a result is returned on its output pin. The action completes immediately without a result, if the call is
asynchronous.
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

Known Sub Types: ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemFunction.gif) [SystemFunction](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemfunction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/LogicalFunction.gif) [LogicalFunction](https://github.com/eclipse/capella/wiki/Metamodel-la#-logicalfunction),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/OperationalActivity.gif) [OperationalActivity](https://github.com/eclipse/capella/wiki/Metamodel-oa#-operationalactivity),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalFunction.gif) [PhysicalFunction](https://github.com/eclipse/capella/wiki/Metamodel-pa#-physicalfunction)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|behavior|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractBehavior](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractbehavior)|0..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CallAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-callaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvocationAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-invocationaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-abstractaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExecutableNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-executablenode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode))*

|Reference|Type|Range|Value|
|--|--|--|--|
|arguments|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-inputpin)|0..*||
|context|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||
|*inActivityPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|opposite(ActivityPartition.ownedNodes)|
|*incoming*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|*inInterruptibleRegion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|inputs|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-inputpin)|0..*||
|*inStructuredNode*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|localPostcondition|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..1||
|localPrecondition|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..1||
|*outgoing*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|outputs|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [OutputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-outputpin)|0..*||
|ownedHandlers|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExceptionHandler](https://github.com/eclipse/capella/wiki/Metamodel-activity#-exceptionhandler)|0..*||
|results|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [OutputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-outputpin)|0..*||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *ObjectNode*

An object node is an activity node that indicates an instance of a particular classifier, possibly in a particular state, may
be available at a particular point in the activity
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

Known Sub Types: ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionInputPort.gif) [FunctionInputPort](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functioninputport),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionOutputPort.gif) [FunctionOutputPort](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionoutputport),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Pin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-pin),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-inputpin),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValuePin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-valuepin),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [OutputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-outputpin)

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|isControlType|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|kindOfNode|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [ObjectNodeKind](https://github.com/eclipse/capella/wiki/Metamodel-activity#-objectnodekind)|0..1|
|ordering|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [ObjectNodeOrderingKind](https://github.com/eclipse/capella/wiki/Metamodel-activity#-objectnodeorderingkind)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|inState|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [IState](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-istate)|0..*||
|selection|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractBehavior](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractbehavior)|0..1||
|upperBound|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|abstractType|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||
|*inActivityPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|opposite(ActivityPartition.ownedNodes)|
|*incoming*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|*inInterruptibleRegion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|*inStructuredNode*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|*outgoing*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *Pin*

A pin is a typed element and multiplicity element that provides values to actions and accepts result values from them
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

Known Sub Types: ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionInputPort.gif) [FunctionInputPort](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functioninputport),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionOutputPort.gif) [FunctionOutputPort](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionoutputport),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-inputpin),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValuePin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-valuepin),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [OutputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-outputpin)

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|isControl|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|



**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ObjectNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-objectnode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement))*
|Attribute|Type|Range|
|--|--|--|
|isControlType|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|kindOfNode|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [ObjectNodeKind](https://github.com/eclipse/capella/wiki/Metamodel-activity#-objectnodekind)|0..1|
|ordering|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [ObjectNodeOrderingKind](https://github.com/eclipse/capella/wiki/Metamodel-activity#-objectnodeorderingkind)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|abstractType|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||
|*inActivityPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|opposite(ActivityPartition.ownedNodes)|
|*incoming*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|*inInterruptibleRegion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|inState|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [IState](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-istate)|0..*||
|*inStructuredNode*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|*outgoing*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|selection|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractBehavior](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractbehavior)|0..1||
|upperBound|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *InputPin*

An input pin is a pin that holds input values to be consumed by an action
[source: UML superstructure v2.2]

An action input pin is a kind of pin that executes an action to determine the values to input to another.
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

Known Sub Types: ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionInputPort.gif) [FunctionInputPort](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functioninputport),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValuePin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-valuepin)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|inputEvaluationAction|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-abstractaction)|0..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Pin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-pin),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ObjectNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-objectnode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement))*
|Attribute|Type|Range|
|--|--|--|
|isControl|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|isControlType|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|kindOfNode|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [ObjectNodeKind](https://github.com/eclipse/capella/wiki/Metamodel-activity#-objectnodekind)|0..1|
|ordering|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [ObjectNodeOrderingKind](https://github.com/eclipse/capella/wiki/Metamodel-activity#-objectnodeorderingkind)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|abstractType|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||
|*inActivityPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|opposite(ActivityPartition.ownedNodes)|
|*incoming*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|*inInterruptibleRegion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|inState|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [IState](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-istate)|0..*||
|*inStructuredNode*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|*outgoing*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|selection|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractBehavior](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractbehavior)|0..1||
|upperBound|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *ValuePin*

A value pin is an input pin that provides a value by evaluating a value specification
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)



**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|value|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|1..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-inputpin),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Pin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-pin),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ObjectNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-objectnode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement))*
|Attribute|Type|Range|
|--|--|--|
|isControl|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|isControlType|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|kindOfNode|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [ObjectNodeKind](https://github.com/eclipse/capella/wiki/Metamodel-activity#-objectnodekind)|0..1|
|ordering|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [ObjectNodeOrderingKind](https://github.com/eclipse/capella/wiki/Metamodel-activity#-objectnodeorderingkind)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|abstractType|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||
|*inActivityPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|opposite(ActivityPartition.ownedNodes)|
|*incoming*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|*inInterruptibleRegion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|inputEvaluationAction|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-abstractaction)|0..1||
|inState|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [IState](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-istate)|0..*||
|*inStructuredNode*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|*outgoing*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|selection|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractBehavior](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractbehavior)|0..1||
|upperBound|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *OutputPin*

An output pin is a pin that holds output values produced by an action
[source: UML superstructure v2.2]

An action input pin is a kind of pin that executes an action to determine the values to input to another.
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

Known Sub Types: ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionOutputPort.gif) [FunctionOutputPort](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionoutputport)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Pin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-pin),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ObjectNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-objectnode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement))*
|Attribute|Type|Range|
|--|--|--|
|isControl|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|isControlType|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|kindOfNode|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [ObjectNodeKind](https://github.com/eclipse/capella/wiki/Metamodel-activity#-objectnodekind)|0..1|
|ordering|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [ObjectNodeOrderingKind](https://github.com/eclipse/capella/wiki/Metamodel-activity#-objectnodeorderingkind)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|abstractType|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||
|*inActivityPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|opposite(ActivityPartition.ownedNodes)|
|*incoming*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|*inInterruptibleRegion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|inState|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [IState](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-istate)|0..*||
|*inStructuredNode*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|*outgoing*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|selection|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractBehavior](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractbehavior)|0..1||
|upperBound|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||

---

