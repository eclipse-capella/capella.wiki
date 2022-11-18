# ![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj@2x.png) interaction
Interaction aims at defining the components interaction language (close from the UML Sequence diagram, partially).

## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SequenceMessage.gif) SequenceMessage

A Message defines a particular communication between Lifelines of an Interaction.
[source:UML Superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|kind|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [MessageKind](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-messagekind)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|exchangeContext|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Constraint.gif) [Constraint](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-constraint)|0..1||
|exchangedItems|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ExchangeItem.gif) [ExchangeItem](https://github.com/eclipse/capella/wiki/Metamodel-information#-exchangeitem)|0..*||
|*invokedOperation*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractEventOperation](https://github.com/eclipse/capella/wiki/Metamodel-information#-abstracteventoperation)|0..1|derived|
|ownedSequenceMessageValuations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SequenceMessageValuation.gif) [SequenceMessageValuation](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-sequencemessagevaluation)|0..*||
|receivingEnd|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/MessageEnd.gif) [MessageEnd](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-messageend)|0..1||
|*receivingFunction*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction)|0..1|receivingEnd.covered.representedInstance.filter(AbstractFunction)|
|*receivingPart*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Part.gif) [Part](https://github.com/eclipse/capella/wiki/Metamodel-cs#-part)|0..1|receivingEnd.covered.representedInstance.filter(Part)|
|sendingEnd|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/MessageEnd.gif) [MessageEnd](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-messageend)|0..1||
|*sendingFunction*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction)|0..1|sendingEnd.covered.representedInstance.filter(AbstractFunction)|
|*sendingPart*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Part.gif) [Part](https://github.com/eclipse/capella/wiki/Metamodel-cs#-part)|0..1|sendingEnd.covered.representedInstance.filter(Part)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Scenario.gif) Scenario

Definition of a dynamic behaviour composed of the following information :
Context, objective, pre-conditions, post-conditions, used capabilities, involved roles & actors, operational exchanges & interactions, processes and activities. Ability to be validated. Temporal & performance description.Criticity.
Scenarios can be gathered in a set of Use Cases.

A scenario describes a temporal dynamic interaction between actors (included the system or possibly its components) through their exchanges, it also describes the initialisation and the evolution of the context of the interaction.
[source:ARCADIA encyclopedia v0.8.0]

A scenario is similar to UML Interaction concept :
An interaction is a unit of behavior that focuses on the observable exchange of information between
ConnectableElements.

A scenario can be compared to an UML sequence diagram :
A sequence diagram describes an Interaction by focusing on the sequence of Messages that are exchanged, along with
their corresponding OccurrenceSpecifications on the Lifelines.
[source:UML Superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|kind|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [ScenarioKind](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-scenariokind)|0..1|
|merged|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|*containedFunctions*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction)|0..*|ownedInstanceRoles.representedInstance.filter(AbstractFunction)|
|*containedParts*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Part.gif) [Part](https://github.com/eclipse/capella/wiki/Metamodel-cs#-part)|0..*|ownedInstanceRoles.representedInstance.filter(Part)|
|ownedConstraintDurations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ConstraintDuration.gif) [ConstraintDuration](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-constraintduration)|0..*||
|ownedEvents|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Event](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-event)|0..*||
|ownedInstanceRoles|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InstanceRole.gif) [InstanceRole](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-instancerole)|0..*||
|ownedInteractionFragments|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment)|0..*||
|ownedMessages|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SequenceMessage.gif) [SequenceMessage](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-sequencemessage)|0..*||
|ownedScenarioRealization|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ScenarioRealization.gif) [ScenarioRealization](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-scenariorealization)|0..*||
|ownedTimeLapses|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TimeLapse](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-timelapse)|0..*||
|postCondition|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Constraint.gif) [Constraint](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-constraint)|0..1||
|preCondition|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Constraint.gif) [Constraint](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-constraint)|0..1||
|*realizedScenarios*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Scenario.gif) [Scenario](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-scenario)|0..*|derived|
|*realizingScenarios*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Scenario.gif) [Scenario](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-scenario)|0..*|derived|
|*referencedScenarios*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Scenario.gif) [Scenario](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-scenario)|0..*|derived|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractBehavior](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractbehavior))*
|Attribute|Type|Range|
|--|--|--|
|isControlOperator|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedParameter|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractParameter](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractparameter)|0..*||
|ownedParameterSet|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractParameterSet](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractparameterset)|0..*||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/MessageEnd.gif) MessageEnd

Specifies the occurrence of events, such as sending and receiving of signals or invoking or receiving of operation calls. A
message occurrence specification is a kind of message end. Messages are generated either by synchronous operation calls
or asynchronous signal sends. They are received by the execution of corresponding accept event actions.

This concept can be compared to UML MessageOccurrenceSpecification.
[source:UML Superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*message*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SequenceMessage.gif) [SequenceMessage](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-sequencemessage)|1..1|derived|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractEnd](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractend),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*covered*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InstanceRole.gif) [InstanceRole](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-instancerole)|1..1|coveredInstanceRoles.filter(InstanceRole)|
|coveredInstanceRoles|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InstanceRole.gif) [InstanceRole](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-instancerole)|1..*||
|event|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Event](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-event)|1..1||
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Execution.gif) Execution

An Execution Specification is a specification of the execution of a unit of behavior or action within the Lifeline. The
duration of an ExecutionSpecification is represented by two ExecutionOccurrenceSpecifications, the start
ExecutionOccurrenceSpecification and the finish ExecutionOccurrenceSpecification.

Execution can be compared to UML Execution Specification.
[source:UML Superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*covered*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InstanceRole.gif) [InstanceRole](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-instancerole)|1..1|derived|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TimeLapse](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-timelapse),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|finish|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment)|1..1||
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|start|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment)|1..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ExecutionEnd.gif) ExecutionEnd

This concept can be compared to UML ExecutionOccurrenceSpecification : 
An ExecutionOccurrenceSpecification represents moments in time at which actions or behaviors start or finish.
[source:UML Superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*execution*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Execution.gif) [Execution](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-execution)|1..1|derived|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractEnd](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractend),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*covered*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InstanceRole.gif) [InstanceRole](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-instancerole)|1..1|coveredInstanceRoles.filter(InstanceRole)|
|coveredInstanceRoles|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InstanceRole.gif) [InstanceRole](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-instancerole)|1..*||
|event|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Event](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-event)|1..1||
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CreationEvent.gif) CreationEvent

A CreationEvent models the creation of an object.
[source:UML Superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Event](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-event),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractEvent](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractevent),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/DestructionEvent.gif) DestructionEvent

A DestructionEvent models the destruction of an object.
[source:UML Superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Event](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-event),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractEvent](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractevent),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ExecutionEvent.gif) ExecutionEvent

An ExecutionEvent models the start or finish of an execution occurrence.
[source:UML Superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Event](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-event),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractEvent](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractevent),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InstanceRole.gif) InstanceRole

Instance role can be compared to UML Lifeline : A lifeline represents an individual participant in the Interaction.
[source:UML Superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractEnds*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractEnd](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractend)|0..*|opposite(AbstractEnd.covered)|
|representedInstance|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInstance](https://github.com/eclipse/capella/wiki/Metamodel-information#-abstractinstance)|1..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractEnd*

This concept can be compared to UML OccurrenceSpecification : The semantics of an OccurrenceSpecification is just the trace of that single OccurrenceSpecification.
The understanding and deeper meaning of the OccurrenceSpecification is dependent upon the associated Message and the
information that it conveys.
[source:UML Superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*covered*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InstanceRole.gif) [InstanceRole](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-instancerole)|1..1|coveredInstanceRoles.filter(InstanceRole)|
|event|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Event](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-event)|1..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|coveredInstanceRoles|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InstanceRole.gif) [InstanceRole](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-instancerole)|1..*||
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) MessageKind

This concept is similar to UML MessageSort :
This is an enumerated type that identifies the type of message.
[source:UML Superstructure v2.2]

Common Types: 


---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *Event*

Event is similar to UML MessageEvent : A message event specifies the receipt by an object of either a call or a signal. MessageEvent is an abstract metaclass.
[source:UML Superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractEvent](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractevent),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/EventReceiptOperation.gif) EventReceiptOperation

This concept is similar to UML ReceiveOperationEvent : This specifies the event of receiving an operation invocation for a particular operation by the target entity.
[source:UML Superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|operation|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractEventOperation](https://github.com/eclipse/capella/wiki/Metamodel-information#-abstracteventoperation)|0..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Event](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-event),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractEvent](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractevent),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/EventSentOperation.gif) EventSentOperation

This concept is similar to UML SendOperationEvent : A SendOperationEvent models the invocation of an operation call.
[source:UML Superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|operation|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractEventOperation](https://github.com/eclipse/capella/wiki/Metamodel-information#-abstracteventoperation)|0..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Event](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-event),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractEvent](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractevent),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/MergeLink.gif) MergeLink

a specific kind of trace, indicating an operation of merge between two entities, for example two scenarios, merged into one in the refinement process towards the lower abstraction level

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Trace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-trace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||
|sourceElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||
|targetElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/RefinementLink.gif) RefinementLink

a kind of trace between a model element at a given design level, and a model element at a low design level, refining the source element.

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Trace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-trace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||
|sourceElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||
|targetElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityRealization.gif) AbstractCapabilityRealization

An abstract capability realization describes an realization between an realizing capability and an realized capability

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*realizedCapability*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|1..1|targetElement.filter(AbstractCapability)|
|*realizingCapability*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|1..1|sourceElement.filter(AbstractCapability)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Allocation](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-allocation),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||
|sourceElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||
|targetElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractCapability*

Base class for Capabilities (Capability and Capability Realization)
[source:UML Superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|abstractCapabilityExtensionPoints|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityExtensionPoint.gif) [AbstractCapabilityExtensionPoint](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapabilityextensionpoint)|0..*||
|availableInStates|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/State.gif) [State](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-state)|0..*||
|*extendedAbstractCapabilities*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|0..*|^extends.extended.filter(AbstractCapability)|
|*extending*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityExtend.gif) [AbstractCapabilityExtend](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapabilityextend)|0..*|opposite(AbstractCapabilityExtend.extended)|
|*extendingAbstractCapabilities*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|0..*|derived|
|extends|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityExtend.gif) [AbstractCapabilityExtend](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapabilityextend)|0..*||
|*includedAbstractCapabilities*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|0..*|includes.included.filter(AbstractCapability)|
|includes|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityInclude.gif) [AbstractCapabilityInclude](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapabilityinclude)|0..*||
|*including*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityInclude.gif) [AbstractCapabilityInclude](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapabilityinclude)|0..*|opposite(AbstractCapabilityInclude.included)|
|*includingAbstractCapabilities*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|0..*|derived|
|*incomingCapabilityAllocation*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityRealization.gif) [AbstractCapabilityRealization](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapabilityrealization)|0..*|incomingTraces.filter(AbstractCapabilityRealization)|
|*involvedAbstractFunctions*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction)|0..*|derived|
|*involvedFunctionalChains*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionalChain.gif) [FunctionalChain](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionalchain)|0..*|derived|
|*outgoingCapabilityAllocation*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityRealization.gif) [AbstractCapabilityRealization](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapabilityrealization)|0..*|outgoingTraces.filter(AbstractCapabilityRealization)|
|ownedAbstractCapabilityRealizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityRealization.gif) [AbstractCapabilityRealization](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapabilityrealization)|0..*||
|ownedAbstractFunctionAbstractCapabilityInvolvements|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractFunctionAbstractCapabilityInvolvement.gif) [AbstractFunctionAbstractCapabilityInvolvement](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractfunctionabstractcapabilityinvolvement)|0..*||
|ownedFunctionalChainAbstractCapabilityInvolvements|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionalChainAbstractCapabilityInvolvement.gif) [FunctionalChainAbstractCapabilityInvolvement](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-functionalchainabstractcapabilityinvolvement)|0..*||
|ownedScenarios|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Scenario.gif) [Scenario](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-scenario)|0..*||
|postCondition|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Constraint.gif) [Constraint](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-constraint)|0..1||
|preCondition|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Constraint.gif) [Constraint](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-constraint)|0..1||
|*sub*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|0..*|subGeneralizations.sub.filter(AbstractCapability)|
|*subGeneralizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityGeneralization.gif) [AbstractCapabilityGeneralization](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapabilitygeneralization)|0..*|opposite(AbstractCapabilityGeneralization.^super)|
|*super*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|0..*|superGeneralizations.^super.filter(AbstractCapability)|
|superGeneralizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityGeneralization.gif) [AbstractCapabilityGeneralization](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapabilitygeneralization)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Structure](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-structure),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolverElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involverelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunctionalChainContainer](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunctionalchaincontainer))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*involvedInvolvements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Involvement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvement)|0..*|derived|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedFunctionalChains|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionalChain.gif) [FunctionalChain](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionalchain)|0..*||
|ownedPropertyValuePkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PropertyValuePkg.gif) [PropertyValuePkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-propertyvaluepkg)|0..*||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityExtend.gif) AbstractCapabilityExtend

A relationship from an extending use case to an extended use case that specifies how and when the behavior defined in
the extending use case can be inserted into the behavior defined in the extended use case.

This concept is similar to UML Extend concept.
[source:UML Superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|extended|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|1..1||
|*extension*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|1..1|opposite(AbstractCapability.^extends)|
|extensionLocation|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityExtensionPoint.gif) [AbstractCapabilityExtensionPoint](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapabilityextensionpoint)|0..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityExtensionPoint.gif) AbstractCapabilityExtensionPoint

An extension point identifies a point in the behavior of a use case where that behavior can be extended by the behavior of
some other (extending) use case, as specified by an extend relationship.

This concept is similar to UML ExtensionPoint.
[source:UML Superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractCapability*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|1..1|opposite(AbstractCapability.abstractCapabilityExtensionPoints)|
|extendLinks|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityExtend.gif) [AbstractCapabilityExtend](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapabilityextend)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedRelationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityGeneralization.gif) AbstractCapabilityGeneralization

A specific kind of generalization link between Capabilities.


The generalization is useful for Capability reuse (override or extension of Capability).

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*sub*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|1..1|opposite(AbstractCapability.superGeneralizations)|
|super|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|1..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityInclude.gif) AbstractCapabilityInclude

The Include is a relationship between two use cases, implying that the behavior of the included use case is inserted into the behavior of the including use case. It is also a kind of NamedElement so that it can have a name in the context of its owning use case. 
The including use case may only depend on the result (value) of the included use case. This value is obtained as a result of the execution of the included use case.

This concept is similar to UML Include concept.
[source:UML Superstructure v2.2]

Note that the included use case is not optional, and is always required for the including use case to execute correctly.

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|included|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|1..1||
|*inclusion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|1..1|opposite(AbstractCapability.includes)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) ScenarioKind

none

Common Types: 


---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *InteractionFragment*

n/a

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|coveredInstanceRoles|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InstanceRole.gif) [InstanceRole](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-instancerole)|1..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InteractionState.gif) InteractionState

n/a

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*covered*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InstanceRole.gif) [InstanceRole](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-instancerole)|1..1|coveredInstanceRoles.filter(InstanceRole)|
|relatedAbstractFunction|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction)|0..1||
|relatedAbstractState|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractState](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-abstractstate)|0..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|coveredInstanceRoles|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InstanceRole.gif) [InstanceRole](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-instancerole)|1..*||
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InteractionUse.gif) InteractionUse

n/a

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|referencedScenario|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Scenario.gif) [Scenario](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-scenario)|0..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractfragment),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TimeLapse](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-timelapse),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|finish|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment)|1..1||
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|start|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment)|1..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CombinedFragment.gif) CombinedFragment

A Combined Fragment.

The concept is closed to the UML Combined Fragment.

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|operator|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [InteractionOperatorKind](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionoperatorkind)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|referencedOperands|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InteractionOperand.gif) [InteractionOperand](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionoperand)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractfragment),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TimeLapse](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-timelapse),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|finish|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment)|1..1||
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|start|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment)|1..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InteractionOperand.gif) InteractionOperand

n/a

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|guard|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Constraint.gif) [Constraint](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-constraint)|0..1||
|referencedInteractionFragments|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|coveredInstanceRoles|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InstanceRole.gif) [InstanceRole](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-instancerole)|1..*||
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) InteractionOperatorKind

n/a

Common Types: 


---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *TimeLapse*

n/a

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|finish|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment)|1..1||
|start|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment)|1..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractFragment*

Base class for Fragments in Scenarios.

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TimeLapse](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-timelapse),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|finish|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment)|1..1||
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|start|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment)|1..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FragmentEnd.gif) FragmentEnd

n/a

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractFragment*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractfragment)|1..1|derived|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|coveredInstanceRoles|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InstanceRole.gif) [InstanceRole](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-instancerole)|1..*||
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionalChainAbstractCapabilityInvolvement.gif) FunctionalChainAbstractCapabilityInvolvement

A functional chain can be involved in capability

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*capability*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|1..1|involver.filter(AbstractCapability)|
|*functionalChain*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionalChain.gif) [FunctionalChain](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionalchain)|1..1|involved.filter(FunctionalChain)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Involvement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|involved|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolvedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvedelement)|1..1||
|*involver*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolverElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involverelement)|1..1|opposite(InvolverElement.involvedInvolvements)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractFunctionAbstractCapabilityInvolvement.gif) AbstractFunctionAbstractCapabilityInvolvement

A function can be involved in a capability.

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*capability*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|1..1|involver.filter(AbstractCapability)|
|*function*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction)|1..1|involved.filter(AbstractFunction)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Involvement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|involved|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolvedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvedelement)|1..1||
|*involver*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolverElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involverelement)|1..1|opposite(InvolverElement.involvedInvolvements)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ScenarioRealization.gif) ScenarioRealization

an allocation link between a scenario, and the scenario that it realizes

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*realizedScenario*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Scenario.gif) [Scenario](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-scenario)|0..1|targetElement.filter(Scenario)|
|*realizingScenario*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Scenario.gif) [Scenario](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-scenario)|0..1|sourceElement.filter(Scenario)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Allocation](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-allocation),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||
|sourceElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||
|targetElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/StateFragment.gif) StateFragment

none

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|relatedAbstractFunction|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction)|0..1||
|relatedAbstractState|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractState](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-abstractstate)|0..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TimeLapse](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-timelapse),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|finish|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment)|1..1||
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|start|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment)|1..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ArmTimerEvent.gif) ArmTimerEvent

n/a

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Event](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-event),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractEvent](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractevent),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CancelTimerEvent.gif) CancelTimerEvent

n/a

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Event](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-event),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractEvent](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractevent),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ConstraintDuration.gif) ConstraintDuration

n/a

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|duration|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EString](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-estring)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|finish|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment)|0..1||
|start|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InteractionFragment](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-interactionfragment)|0..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SequenceMessageValuation.gif) SequenceMessageValuation


Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|exchangeItemElement|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ExchangeItemElement.gif) [ExchangeItemElement](https://github.com/eclipse/capella/wiki/Metamodel-information#-exchangeitemelement)|0..1||
|value|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---

