# ![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj@2x.png) modellingcore
ModellingCore aims at defining the core concepts of any modelling language.

## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *ModelElement*

common base for all Capella elements

Common Types: 

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|id|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EString](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-estring)|1..1|
|sid|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EString](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-estring)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|*constraints*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..*|opposite(AbstractConstraint.constrainedElements)|
|ownedConstraints|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..*||
|ownedMigratedElements|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)|0..*||


---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractRelationship*

A relationship references one or more related elements. Relationship is an abstract metaclass
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||


---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractNamedElement*

A named element represents elements that may have a name. The name is used for identification of the named element
within the namespace in which it is defined. A named element also has a qualified name that allows it to be
unambiguously identified within a hierarchy of nested namespaces. NamedElement is an abstract metaclass.
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|name|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EString](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-estring)|0..1|



---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *InformationsExchanger*

a model element that is the source and/or destination of information flows

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingInformationFlows*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..*|opposite(AbstractInformationFlow.target)|
|*informationFlows*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..*|derived|
|*outgoingInformationFlows*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..*|opposite(AbstractInformationFlow.source)|


---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *TraceableElement*

Base abstract class supporting the ability to trace a model element to/from other elements

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|


---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *FinalizableElement*

none

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|final|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|



---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *PublishableElement*

none

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|visibleInDoc|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|visibleInLM|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|



---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractType*

base abstract class supporting the definition of data types

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|


---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractTypedElement*

a (named) model element to which a specific type is associated

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|abstractType|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||


---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractTrace*

abstract base class supporting the ability to define a trace relationship between two model elements

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|sourceElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||
|targetElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractConstraint*

specifies a constraint applying to a given set of model elements

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|constrainedElements|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)|0..*||
|*context*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)|0..1|opposite(ModelElement.ownedConstraints)|
|ownedSpecification|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||


---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *ValueSpecification*

A value specification is the specification of a (possibly empty) set of instances, including both objects and data values
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|abstractType|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractParameter*

A parameter is a specification of an argument used to pass information into or out of an invocation of a behavioral
feature.
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|effect|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [ParameterEffectKind](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-parametereffectkind)|0..1|
|isException|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|isOptional|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|isStream|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|kindOfRate|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [RateKind](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-ratekind)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|parameterSet|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractParameterSet](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractparameterset)|0..*||
|probability|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||
|rate|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|abstractType|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) ParameterEffectKind

The datatype ParameterEffectKind is an enumeration that indicates the effect of a behavior on values passed in or out of
its parameters
[source: UML superstructure v2.2]

Common Types: 


---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractParameterSet*

A parameter set is an element that provides alternative sets of inputs or outputs that a behavior may use.
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|ownedConditions|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..*||
|parameters|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractParameter](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractparameter)|1..*||
|probability|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ValueSpecification](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-valuespecification)|0..1||


---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) RateKind

enumeration containing the possible caracterizations for the rate of a streaming parameter

Common Types: 


---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractInformationFlow*

An InformationFlow specifies that one or more information items circulates from its sources to its targets. Information
flows require some kind of 'information channel' for transmitting information items from the source to the destination.
An information channel is represented in various ways depending on the nature of its sources and targets.
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|convoyedInformations|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractExchangeItem](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractexchangeitem)|0..*||
|realizations|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship)|0..*||
|source|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InformationsExchanger](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-informationsexchanger)|1..1||
|target|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InformationsExchanger](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-informationsexchanger)|1..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship))*

|Reference|Type|Range|Value|
|--|--|--|--|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractExchangeItem*

Set of exchanged element (e.g. data, material...) expected or provided, exchanged between ports

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *IState*

A vertex is an abstraction of a node in a state machine graph. In general, it can be the source or destination of any number
of transitions.
[source:UML Superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|exploitedStates|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [IState](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-istate)|0..*||
|referencedStates|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [IState](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-istate)|0..*||


---

