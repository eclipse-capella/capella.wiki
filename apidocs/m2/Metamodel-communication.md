# ![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj@2x.png) communication
sub-package containing the elements invovled in communication between elements (messages, signals, ...)

## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *CommunicationItem*

Generic class serving as a common parent for dedicated communication artifacts

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|visibility|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [VisibilityKind](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-visibilitykind)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|ownedStateMachines|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/StateMachine.gif) [StateMachine](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-statemachine)|0..*||
|*properties*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Property.gif) [Property](https://github.com/eclipse/capella/wiki/Metamodel-information#-property)|0..*|ownedFeatures.filter(Property)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Classifier](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-classifier),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Type](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-type),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValueContainer](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavaluecontainer),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Structure](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-structure))*
|Attribute|Type|Range|
|--|--|--|
|abstract|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|
|*containedProperties*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Property.gif) [Property](https://github.com/eclipse/capella/wiki/Metamodel-information#-property)|0..*|ownedFeatures.filter(Property)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedDataValues|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavalue)|0..*||
|ownedFeatures|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Feature](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-feature)|0..*||
|ownedGeneralizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*||
|ownedPropertyValuePkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PropertyValuePkg.gif) [PropertyValuePkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-propertyvaluepkg)|0..*||
|*sub*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement)|0..*|subGeneralizations.sub.filter(GeneralizableElement)|
|*subGeneralizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*|opposite(Generalization.^super)|
|*super*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement)|0..*|superGeneralizations.^super.filter(GeneralizableElement)|
|*superGeneralizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*|opposite(Generalization.sub)|
|*typedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TypedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-typedelement)|0..*|abstractTypedElements.filter(TypedElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Exception.gif) Exception

A piece of  information raised (typically by an operation) to mention the occurence of an abnormal condition

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CommunicationItem](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationitem),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Classifier](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-classifier),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Type](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-type),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValueContainer](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavaluecontainer),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Structure](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-structure))*
|Attribute|Type|Range|
|--|--|--|
|abstract|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|visibility|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [VisibilityKind](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-visibilitykind)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|
|*containedProperties*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Property.gif) [Property](https://github.com/eclipse/capella/wiki/Metamodel-information#-property)|0..*|ownedFeatures.filter(Property)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedDataValues|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavalue)|0..*||
|ownedFeatures|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Feature](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-feature)|0..*||
|ownedGeneralizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*||
|ownedPropertyValuePkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PropertyValuePkg.gif) [PropertyValuePkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-propertyvaluepkg)|0..*||
|ownedStateMachines|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/StateMachine.gif) [StateMachine](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-statemachine)|0..*||
|*properties*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Property.gif) [Property](https://github.com/eclipse/capella/wiki/Metamodel-information#-property)|0..*|ownedFeatures.filter(Property)|
|*sub*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement)|0..*|subGeneralizations.sub.filter(GeneralizableElement)|
|*subGeneralizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*|opposite(Generalization.^super)|
|*super*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement)|0..*|superGeneralizations.^super.filter(GeneralizableElement)|
|*superGeneralizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*|opposite(Generalization.sub)|
|*typedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TypedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-typedelement)|0..*|abstractTypedElements.filter(TypedElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Message.gif) Message

A piece of information flowing between two model elements

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CommunicationItem](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationitem),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Classifier](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-classifier),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Type](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-type),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValueContainer](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavaluecontainer),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Structure](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-structure))*
|Attribute|Type|Range|
|--|--|--|
|abstract|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|visibility|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [VisibilityKind](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-visibilitykind)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|
|*containedProperties*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Property.gif) [Property](https://github.com/eclipse/capella/wiki/Metamodel-information#-property)|0..*|ownedFeatures.filter(Property)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedDataValues|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavalue)|0..*||
|ownedFeatures|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Feature](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-feature)|0..*||
|ownedGeneralizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*||
|ownedPropertyValuePkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PropertyValuePkg.gif) [PropertyValuePkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-propertyvaluepkg)|0..*||
|ownedStateMachines|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/StateMachine.gif) [StateMachine](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-statemachine)|0..*||
|*properties*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Property.gif) [Property](https://github.com/eclipse/capella/wiki/Metamodel-information#-property)|0..*|ownedFeatures.filter(Property)|
|*sub*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement)|0..*|subGeneralizations.sub.filter(GeneralizableElement)|
|*subGeneralizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*|opposite(Generalization.^super)|
|*super*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement)|0..*|superGeneralizations.^super.filter(GeneralizableElement)|
|*superGeneralizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*|opposite(Generalization.sub)|
|*typedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TypedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-typedelement)|0..*|abstractTypedElements.filter(TypedElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/MessageReference.gif) MessageReference

Implementation class supporting the referencing of a Message element

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|message|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Message.gif) [Message](https://github.com/eclipse/capella/wiki/Metamodel-communication#-message)|1..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *MessageReferencePkg*

a container for message references elements

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|ownedMessageReferences|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/MessageReference.gif) [MessageReference](https://github.com/eclipse/capella/wiki/Metamodel-communication#-messagereference)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Structure](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-structure),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedPropertyValuePkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PropertyValuePkg.gif) [PropertyValuePkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-propertyvaluepkg)|0..*||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Signal.gif) Signal

A signal is a specification of send request instances communicated between objects. The receiving object handles the
received request instances as specified by its receptions. The data carried by a send request (which was passed to it by the
send invocation occurrence that caused that request) are represented as attributes of the signal. A signal is defined
independently of the classifiers handling the signal occurrence
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|signalInstances|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SignalInstance.gif) [SignalInstance](https://github.com/eclipse/capella/wiki/Metamodel-communication#-signalinstance)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CommunicationItem](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationitem),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Classifier](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-classifier),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Type](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-type),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValueContainer](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavaluecontainer),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Structure](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-structure),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractSignal](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractsignal))*
|Attribute|Type|Range|
|--|--|--|
|abstract|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|visibility|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [VisibilityKind](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-visibilitykind)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|
|*containedProperties*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Property.gif) [Property](https://github.com/eclipse/capella/wiki/Metamodel-information#-property)|0..*|ownedFeatures.filter(Property)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedDataValues|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavalue)|0..*||
|ownedFeatures|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Feature](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-feature)|0..*||
|ownedGeneralizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*||
|ownedPropertyValuePkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PropertyValuePkg.gif) [PropertyValuePkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-propertyvaluepkg)|0..*||
|ownedStateMachines|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/StateMachine.gif) [StateMachine](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-statemachine)|0..*||
|*properties*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Property.gif) [Property](https://github.com/eclipse/capella/wiki/Metamodel-information#-property)|0..*|ownedFeatures.filter(Property)|
|*sub*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement)|0..*|subGeneralizations.sub.filter(GeneralizableElement)|
|*subGeneralizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*|opposite(Generalization.^super)|
|*super*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement)|0..*|superGeneralizations.^super.filter(GeneralizableElement)|
|*superGeneralizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*|opposite(Generalization.sub)|
|*typedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TypedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-typedelement)|0..*|abstractTypedElements.filter(TypedElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SignalInstance.gif) SignalInstance

instance of a Signal element

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInstance](https://github.com/eclipse/capella/wiki/Metamodel-information#-abstractinstance),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Property.gif) [Property](https://github.com/eclipse/capella/wiki/Metamodel-information#-property),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Feature](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-feature),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TypedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-typedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [MultiplicityElement](https://github.com/eclipse/capella/wiki/Metamodel-information#-multiplicityelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [FinalizableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-finalizableelement))*
|Attribute|Type|Range|
|--|--|--|
|aggregationKind|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [AggregationKind](https://github.com/eclipse/capella/wiki/Metamodel-information#-aggregationkind)|0..1|
|final|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|isAbstract|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|isDerived|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|isPartOfKey|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|isReadOnly|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|isStatic|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|maxInclusive|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|minInclusive|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|ordered|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|unique|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|visibility|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [VisibilityKind](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-visibilitykind)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|abstractType|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||
|*association*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Association.gif) [Association](https://github.com/eclipse/capella/wiki/Metamodel-information#-association)|0..1|opposite(Association.navigableMembers)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedDefaultValue|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavalue)|0..1||
|ownedMaxCard|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NumericValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-numericvalue)|0..1||
|ownedMaxLength|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NumericValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-numericvalue)|0..1||
|ownedMaxValue|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavalue)|0..1||
|ownedMinCard|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NumericValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-numericvalue)|0..1||
|ownedMinLength|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NumericValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-numericvalue)|0..1||
|ownedMinValue|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavalue)|0..1||
|ownedNullValue|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavalue)|0..1||
|*representingInstanceRoles*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InstanceRole.gif) [InstanceRole](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-instancerole)|0..*|opposite(InstanceRole.representedInstance)|
|*type*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Type](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-type)|0..1|abstractType.filter(Type)|

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) CommunicationLinkKind

enumeration listing the various possibilities of communication links

Common Types: 


---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) CommunicationLinkProtocol

enumeration listing the various possibilities for the protocol of the communication link

Common Types: 


---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) CommunicationLink

describes a link of communication using exchange items

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|kind|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [CommunicationLinkKind](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlinkkind)|0..1|
|protocol|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [CommunicationLinkProtocol](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlinkprotocol)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|exchangeItem|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ExchangeItem.gif) [ExchangeItem](https://github.com/eclipse/capella/wiki/Metamodel-information#-exchangeitem)|0..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *CommunicationLinkExchanger*

describes an element which can communicate using ExchangeItems

Common Types: 

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*access*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*acquire*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*call*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*consume*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*execute*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|ownedCommunicationLinks|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*||
|*produce*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*receive*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*send*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*transmit*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*write*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|


---

