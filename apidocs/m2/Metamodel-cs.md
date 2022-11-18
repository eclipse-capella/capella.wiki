# ![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj@2x.png) cs
CompositeStructure aims at defining the common component approach composite structure pattern language (close to the UML Composite structure).

## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *BlockArchitecture*

Parent class for deriving specific architectures for each design phase

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*allocatedArchitectures*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [BlockArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-cs#-blockarchitecture)|0..*|provisionedArchitectureAllocations.allocatedArchitecture.filter(BlockArchitecture)|
|*allocatingArchitectures*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [BlockArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-cs#-blockarchitecture)|0..*|provisioningArchitectureAllocations.allocatingArchitecture.filter(BlockArchitecture)|
|ownedAbstractCapabilityPkg|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapabilityPkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-abstractcapabilitypkg)|0..1||
|ownedDataPkg|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/DataPkg.gif) [DataPkg](https://github.com/eclipse/capella/wiki/Metamodel-information#-datapkg)|0..1||
|ownedInterfacePkg|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfacePkg.gif) [InterfacePkg](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfacepkg)|0..1||
|ownedRequirementPkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/RequirementsPkg.gif) [RequirementsPkg](https://github.com/eclipse/capella/wiki/Metamodel-requirement#-requirementspkg)|0..*||
|*provisionedArchitectureAllocations*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ArchitectureAllocation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-architectureallocation)|0..*|outgoingTraces.filter(ArchitectureAllocation)|
|*provisioningArchitectureAllocations*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ArchitectureAllocation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-architectureallocation)|0..*|incomingTraces.filter(ArchitectureAllocation)|
|*system*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component)|0..1|derived|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunctionalArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunctionalarchitecture),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModellingArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-modellingarchitecture),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Structure](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-structure),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedComponentExchangeCategories|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchangeCategory.gif) [ComponentExchangeCategory](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchangecategory)|0..*||
|ownedComponentExchangeRealizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchangeRealization.gif) [ComponentExchangeRealization](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchangerealization)|0..*||
|ownedComponentExchanges|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchange.gif) [ComponentExchange](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchange)|0..*||
|ownedFunctionalAllocations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentFunctionalAllocation.gif) [ComponentFunctionalAllocation](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentfunctionalallocation)|0..*||
|ownedFunctionPkg|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [FunctionPkg](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionpkg)|0..1||
|ownedPropertyValuePkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PropertyValuePkg.gif) [PropertyValuePkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-propertyvaluepkg)|0..*||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *Block*

A modular unit that describes the structure of a system or element.
[source: SysML specification v1.1]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|ownedAbstractCapabilityPkg|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapabilityPkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-abstractcapabilitypkg)|0..1||
|ownedDataPkg|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/DataPkg.gif) [DataPkg](https://github.com/eclipse/capella/wiki/Metamodel-information#-datapkg)|0..1||
|ownedInterfacePkg|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfacePkg.gif) [InterfacePkg](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfacepkg)|0..1||
|ownedStateMachines|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/StateMachine.gif) [StateMachine](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-statemachine)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModellingBlock](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-modellingblock),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Type](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-type),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunctionalBlock](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunctionalblock))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|
|*allocatedFunctions*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction)|0..*|functionalAllocations.function.filter(AbstractFunction)|
|*functionalAllocations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentFunctionalAllocation.gif) [ComponentFunctionalAllocation](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentfunctionalallocation)|0..*|outgoingTraces.filter(ComponentFunctionalAllocation)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedComponentExchangeCategories|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchangeCategory.gif) [ComponentExchangeCategory](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchangecategory)|0..*||
|ownedComponentExchanges|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchange.gif) [ComponentExchange](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchange)|0..*||
|ownedFunctionalAllocation|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentFunctionalAllocation.gif) [ComponentFunctionalAllocation](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentfunctionalallocation)|0..*||
|*typedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TypedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-typedelement)|0..*|abstractTypedElements.filter(TypedElement)|

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *ComponentArchitecture*

A specialized kind of BlockArchitecture, serving as a parent class for the various architecture levels, from System analysis down to EPBS architecture

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [BlockArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-cs#-blockarchitecture),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunctionalArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunctionalarchitecture),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModellingArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-modellingarchitecture),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Structure](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-structure),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*allocatedArchitectures*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [BlockArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-cs#-blockarchitecture)|0..*|provisionedArchitectureAllocations.allocatedArchitecture.filter(BlockArchitecture)|
|*allocatingArchitectures*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [BlockArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-cs#-blockarchitecture)|0..*|provisioningArchitectureAllocations.allocatingArchitecture.filter(BlockArchitecture)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedAbstractCapabilityPkg|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapabilityPkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-abstractcapabilitypkg)|0..1||
|ownedComponentExchangeCategories|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchangeCategory.gif) [ComponentExchangeCategory](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchangecategory)|0..*||
|ownedComponentExchangeRealizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchangeRealization.gif) [ComponentExchangeRealization](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchangerealization)|0..*||
|ownedComponentExchanges|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchange.gif) [ComponentExchange](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchange)|0..*||
|ownedDataPkg|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/DataPkg.gif) [DataPkg](https://github.com/eclipse/capella/wiki/Metamodel-information#-datapkg)|0..1||
|ownedFunctionalAllocations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentFunctionalAllocation.gif) [ComponentFunctionalAllocation](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentfunctionalallocation)|0..*||
|ownedFunctionPkg|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [FunctionPkg](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionpkg)|0..1||
|ownedInterfacePkg|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfacePkg.gif) [InterfacePkg](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfacepkg)|0..1||
|ownedPropertyValuePkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PropertyValuePkg.gif) [PropertyValuePkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-propertyvaluepkg)|0..*||
|ownedRequirementPkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/RequirementsPkg.gif) [RequirementsPkg](https://github.com/eclipse/capella/wiki/Metamodel-requirement#-requirementspkg)|0..*||
|*provisionedArchitectureAllocations*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ArchitectureAllocation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-architectureallocation)|0..*|outgoingTraces.filter(ArchitectureAllocation)|
|*provisioningArchitectureAllocations*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ArchitectureAllocation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-architectureallocation)|0..*|incomingTraces.filter(ArchitectureAllocation)|
|*system*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component)|0..1|derived|

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *Component*

An entity, with discrete structure within the system, that interacts with other Components of the system, thereby contributing at its lowest level to the system properties and characteristics.
[source: Sys EM , ISO/IEC CD 15288]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|actor|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|1..1|
|human|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|1..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|*containedComponentPorts*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentPort.gif) [ComponentPort](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentport)|0..*|ownedFeatures.filter(ComponentPort)|
|*containedParts*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Part.gif) [Part](https://github.com/eclipse/capella/wiki/Metamodel-cs#-part)|0..*|ownedFeatures.filter(Part)|
|*containedPhysicalPorts*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPort.gif) [PhysicalPort](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalport)|0..*|ownedFeatures.filter(PhysicalPort)|
|*implementedInterfaceLinks*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfaceImplementation.gif) [InterfaceImplementation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceimplementation)|0..*|ownedInterfaceImplementations.filter(InterfaceImplementation)|
|*implementedInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|implementedInterfaceLinks.implementedInterface.filter(Interface)|
|ownedComponentRealizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentRealization.gif) [ComponentRealization](https://github.com/eclipse/capella/wiki/Metamodel-cs#-componentrealization)|0..*||
|ownedInterfaceImplementations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfaceImplementation.gif) [InterfaceImplementation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceimplementation)|0..*||
|ownedInterfaceUses|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfaceUse.gif) [InterfaceUse](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceuse)|0..*||
|ownedPhysicalLinkCategories|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLinkCategory.gif) [PhysicalLinkCategory](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicallinkcategory)|0..*||
|ownedPhysicalLinks|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLink.gif) [PhysicalLink](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicallink)|0..*||
|ownedPhysicalPath|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPath.gif) [PhysicalPath](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalpath)|0..*||
|*providedInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|containedComponentPorts.providedInterfaces.filter(Interface)|
|*realizedComponents*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component)|0..*|derived|
|*realizingComponents*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component)|0..*|derived|
|*representingParts*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Part.gif) [Part](https://github.com/eclipse/capella/wiki/Metamodel-cs#-part)|0..*|typedElements.filter(Part)|
|*requiredInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|containedComponentPorts.requiredInterfaces.filter(Interface)|
|*usedInterfaceLinks*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfaceUse.gif) [InterfaceUse](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceuse)|0..*|ownedInterfaceUses.filter(InterfaceUse)|
|*usedInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|usedInterfaceLinks.usedInterface.filter(Interface)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Block](https://github.com/eclipse/capella/wiki/Metamodel-cs#-block),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModellingBlock](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-modellingblock),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Type](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-type),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunctionalBlock](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunctionalblock),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Classifier](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-classifier),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterfaceAllocator](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceallocator),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CommunicationLinkExchanger](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlinkexchanger))*
|Attribute|Type|Range|
|--|--|--|
|abstract|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|
|*access*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*acquire*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*allocatedFunctions*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction)|0..*|functionalAllocations.function.filter(AbstractFunction)|
|*allocatedInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|provisionedInterfaceAllocations.allocatedInterface.filter(Interface)|
|*call*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*consume*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*containedProperties*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Property.gif) [Property](https://github.com/eclipse/capella/wiki/Metamodel-information#-property)|0..*|ownedFeatures.filter(Property)|
|*execute*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*functionalAllocations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentFunctionalAllocation.gif) [ComponentFunctionalAllocation](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentfunctionalallocation)|0..*|outgoingTraces.filter(ComponentFunctionalAllocation)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedAbstractCapabilityPkg|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapabilityPkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-abstractcapabilitypkg)|0..1||
|ownedCommunicationLinks|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*||
|ownedComponentExchangeCategories|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchangeCategory.gif) [ComponentExchangeCategory](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchangecategory)|0..*||
|ownedComponentExchanges|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchange.gif) [ComponentExchange](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchange)|0..*||
|ownedDataPkg|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/DataPkg.gif) [DataPkg](https://github.com/eclipse/capella/wiki/Metamodel-information#-datapkg)|0..1||
|ownedFeatures|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Feature](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-feature)|0..*||
|ownedFunctionalAllocation|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentFunctionalAllocation.gif) [ComponentFunctionalAllocation](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentfunctionalallocation)|0..*||
|ownedGeneralizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*||
|ownedInterfaceAllocations|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterfaceAllocation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceallocation)|0..*||
|ownedInterfacePkg|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfacePkg.gif) [InterfacePkg](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfacepkg)|0..1||
|ownedStateMachines|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/StateMachine.gif) [StateMachine](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-statemachine)|0..*||
|*produce*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*provisionedInterfaceAllocations*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterfaceAllocation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceallocation)|0..*|outgoingTraces.filter(InterfaceAllocation)|
|*receive*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*send*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*sub*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement)|0..*|subGeneralizations.sub.filter(GeneralizableElement)|
|*subGeneralizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*|opposite(Generalization.^super)|
|*super*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement)|0..*|superGeneralizations.^super.filter(GeneralizableElement)|
|*superGeneralizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*|opposite(Generalization.sub)|
|*transmit*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*typedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TypedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-typedelement)|0..*|abstractTypedElements.filter(TypedElement)|
|*write*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Part.gif) Part

In SysML, a Part is an owned property of a Block
[source: SysML glossary for SysML v1.0]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*deployedParts*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Part.gif) [Part](https://github.com/eclipse/capella/wiki/Metamodel-cs#-part)|0..*|deploymentLinks.deployedElement.filter(Part)|
|*deployingParts*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Part.gif) [Part](https://github.com/eclipse/capella/wiki/Metamodel-cs#-part)|0..*|deployingLinks.location.filter(Part)|
|ownedAbstractType|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||
|ownedDeploymentLinks|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractDeploymentLink](https://github.com/eclipse/capella/wiki/Metamodel-cs#-abstractdeploymentlink)|0..*||
|*providedInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|derived|
|*requiredInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|derived|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInstance](https://github.com/eclipse/capella/wiki/Metamodel-information#-abstractinstance),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Property.gif) [Property](https://github.com/eclipse/capella/wiki/Metamodel-information#-property),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Feature](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-feature),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TypedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-typedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [MultiplicityElement](https://github.com/eclipse/capella/wiki/Metamodel-information#-multiplicityelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [FinalizableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-finalizableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InformationsExchanger](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-informationsexchanger),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DeployableElement](https://github.com/eclipse/capella/wiki/Metamodel-cs#-deployableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DeploymentTarget](https://github.com/eclipse/capella/wiki/Metamodel-cs#-deploymenttarget),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractPathInvolvedElement](https://github.com/eclipse/capella/wiki/Metamodel-cs#-abstractpathinvolvedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolvedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvedelement))*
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
|*deployingLinks*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractDeploymentLink](https://github.com/eclipse/capella/wiki/Metamodel-cs#-abstractdeploymentlink)|0..*|opposite(AbstractDeploymentLink.deployedElement)|
|*deploymentLinks*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractDeploymentLink](https://github.com/eclipse/capella/wiki/Metamodel-cs#-abstractdeploymentlink)|0..*|opposite(AbstractDeploymentLink.location)|
|*incomingInformationFlows*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..*|opposite(AbstractInformationFlow.target)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*informationFlows*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..*|derived|
|*involvingInvolvements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Involvement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvement)|0..*|opposite(Involvement.involved)|
|*outgoingInformationFlows*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..*|opposite(AbstractInformationFlow.source)|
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
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *ArchitectureAllocation*

Mediator class between BlockArchitecture elements, to represent an allocation link

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*allocatedArchitecture*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [BlockArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-cs#-blockarchitecture)|1..1|targetElement.filter(BlockArchitecture)|
|*allocatingArchitecture*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [BlockArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-cs#-blockarchitecture)|1..1|sourceElement.filter(BlockArchitecture)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Allocation](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-allocation),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||
|sourceElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||
|targetElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentRealization.gif) ComponentRealization


Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*realizedComponent*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component)|0..1|targetElement.filter(Component)|
|*realizingComponent*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component)|0..1|sourceElement.filter(Component)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Allocation](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-allocation),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||
|sourceElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||
|targetElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfacePkg.gif) InterfacePkg

A container for Interface elements

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|ownedInterfacePkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfacePkg.gif) [InterfacePkg](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfacepkg)|0..*||
|ownedInterfaces|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [MessageReferencePkg](https://github.com/eclipse/capella/wiki/Metamodel-communication#-messagereferencepkg),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Structure](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-structure),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractDependenciesPkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-abstractdependenciespkg),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractExchangeItemPkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-abstractexchangeitempkg))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedExchangeItems|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ExchangeItem.gif) [ExchangeItem](https://github.com/eclipse/capella/wiki/Metamodel-information#-exchangeitem)|0..*||
|ownedMessageReferences|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/MessageReference.gif) [MessageReference](https://github.com/eclipse/capella/wiki/Metamodel-communication#-messagereference)|0..*||
|ownedPropertyValuePkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PropertyValuePkg.gif) [PropertyValuePkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-propertyvaluepkg)|0..*||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) Interface

An interface is a kind of classifier that represents a declaration of a set of coherent public features and obligations. An
interface specifies a contract; any instance of a classifier that realizes the interface must fulfill that contract.
[source: UML superstructure v2.2]

Interfaces are defined by functional and physical characteristics that exist at a common boundary with co-functioning items and allow systems, equipment, software, and system data to be compatible.


That design feature of one piece of equipment that affects a design feature of another piece of equipment. 
An interface can extend beyond the physical boundary between two items. (For example, the weight and center of gravity of one item can affect the interfacing item; however, the center of gravity is rarely located at the physical boundary.
An electrical interface generally extends to the first isolating element rather than terminating at a series of connector pins.)

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|mechanism|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EString](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-estring)|0..1|
|structural|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|*allocatingComponents*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component)|0..*|provisioningInterfaceAllocations.allocatingInterfaceAllocator.filter(Component)|
|*allocatingInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|provisioningInterfaceAllocations.allocatingInterfaceAllocator.filter(Interface)|
|*exchangeItems*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ExchangeItem.gif) [ExchangeItem](https://github.com/eclipse/capella/wiki/Metamodel-information#-exchangeitem)|0..*|ownedExchangeItemAllocations.allocatedItem.filter(ExchangeItem)|
|*implementorComponents*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component)|0..*|interfaceImplementations.interfaceImplementor.filter(Component)|
|*interfaceImplementations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfaceImplementation.gif) [InterfaceImplementation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceimplementation)|0..*|opposite(InterfaceImplementation.implementedInterface)|
|*interfaceUses*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfaceUse.gif) [InterfaceUse](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceuse)|0..*|opposite(InterfaceUse.usedInterface)|
|ownedExchangeItemAllocations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ExchangeItemAllocation.gif) [ExchangeItemAllocation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-exchangeitemallocation)|0..*||
|*providingComponentPorts*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentPort.gif) [ComponentPort](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentport)|0..*|opposite(ComponentPort.providedInterfaces)|
|*providingComponents*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component)|0..*|derived|
|*provisioningInterfaceAllocations*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterfaceAllocation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceallocation)|0..*|incomingTraces.filter(InterfaceAllocation)|
|*realizedContextInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|derived|
|*realizedLogicalInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|derived|
|*realizingLogicalInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|derived|
|*realizingPhysicalInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|derived|
|*requiringComponentPorts*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentPort.gif) [ComponentPort](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentport)|0..*|opposite(ComponentPort.requiredInterfaces)|
|*requiringComponents*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component)|0..*|derived|
|*userComponents*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component)|0..*|interfaceUses.interfaceUser.filter(Component)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralClass](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalclass),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Classifier](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-classifier),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Type](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-type),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [FinalizableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-finalizableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterfaceAllocator](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceallocator))*
|Attribute|Type|Range|
|--|--|--|
|abstract|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|final|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|visibility|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [VisibilityKind](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-visibilitykind)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|
|*allocatedInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|provisionedInterfaceAllocations.allocatedInterface.filter(Interface)|
|*containedOperations*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Operation](https://github.com/eclipse/capella/wiki/Metamodel-information#-operation)|0..*|ownedFeatures.filter(Operation)|
|*containedProperties*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Property.gif) [Property](https://github.com/eclipse/capella/wiki/Metamodel-information#-property)|0..*|ownedFeatures.filter(Property)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|nestedGeneralClasses|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralClass](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalclass)|0..*||
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedFeatures|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Feature](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-feature)|0..*||
|ownedGeneralizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*||
|ownedInterfaceAllocations|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterfaceAllocation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceallocation)|0..*||
|*provisionedInterfaceAllocations*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterfaceAllocation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceallocation)|0..*|outgoingTraces.filter(InterfaceAllocation)|
|*sub*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement)|0..*|subGeneralizations.sub.filter(GeneralizableElement)|
|*subGeneralizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*|opposite(Generalization.^super)|
|*super*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement)|0..*|superGeneralizations.^super.filter(GeneralizableElement)|
|*superGeneralizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*|opposite(Generalization.sub)|
|*typedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TypedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-typedelement)|0..*|abstractTypedElements.filter(TypedElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfaceImplementation.gif) InterfaceImplementation

Mediator class between an Interface and its implementor (typically a Component)


An InterfaceRealization is a specialized Realization relationship between a Classifier and an Interface. This relationship
signifies that the realizing classifier conforms to the contract specified by the Interface.
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|implementedInterface|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|1..1||
|*interfaceImplementor*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component)|1..1|opposite(Component.ownedInterfaceImplementations)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfaceUse.gif) InterfaceUse

Mediator class between an interface and its user (typically a Component)

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*interfaceUser*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component)|1..1|opposite(Component.ownedInterfaceUses)|
|usedInterface|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|1..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *InterfaceAllocation*

Mediator class between an Interface and an element that allocates to/from it.

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*allocatedInterface*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|1..1|targetElement.filter(Interface)|
|*allocatingInterfaceAllocator*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterfaceAllocator](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceallocator)|1..1|sourceElement.filter(InterfaceAllocator)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Allocation](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-allocation),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||
|sourceElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||
|targetElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *InterfaceAllocator*

Base class for elements that need to be involved in an allocation link to/from an Interface

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*allocatedInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|provisionedInterfaceAllocations.allocatedInterface.filter(Interface)|
|ownedInterfaceAllocations|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterfaceAllocation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceallocation)|0..*||
|*provisionedInterfaceAllocations*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterfaceAllocation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceallocation)|0..*|outgoingTraces.filter(InterfaceAllocation)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ExchangeItemAllocation.gif) ExchangeItemAllocation

Allocation link between exchange items and interface that support them

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement)

**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|receiveProtocol|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [CommunicationLinkProtocol](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlinkprotocol)|0..1|
|sendProtocol|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [CommunicationLinkProtocol](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlinkprotocol)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|allocatedItem|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ExchangeItem.gif) [ExchangeItem](https://github.com/eclipse/capella/wiki/Metamodel-information#-exchangeitem)|0..1||
|*allocatingInterface*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..1|opposite(Interface.ownedExchangeItemAllocations)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractEventOperation](https://github.com/eclipse/capella/wiki/Metamodel-information#-abstracteventoperation),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [FinalizableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-finalizableelement))*
|Attribute|Type|Range|
|--|--|--|
|final|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*invokingSequenceMessages*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SequenceMessage.gif) [SequenceMessage](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-sequencemessage)|0..*|derived|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *DeployableElement*

characterizes a physical model element that is intended to be deployed on a given (physical) target

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*deployingLinks*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractDeploymentLink](https://github.com/eclipse/capella/wiki/Metamodel-cs#-abstractdeploymentlink)|0..*|opposite(AbstractDeploymentLink.deployedElement)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *DeploymentTarget*

the physical target that will host a deployable element

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*deploymentLinks*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractDeploymentLink](https://github.com/eclipse/capella/wiki/Metamodel-cs#-abstractdeploymentlink)|0..*|opposite(AbstractDeploymentLink.location)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractDeploymentLink*

the link between a physical element, and the physical target onto which it is deployed

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|deployedElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DeployableElement](https://github.com/eclipse/capella/wiki/Metamodel-cs#-deployableelement)|1..1||
|location|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DeploymentTarget](https://github.com/eclipse/capella/wiki/Metamodel-cs#-deploymenttarget)|1..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractPathInvolvedElement*

An involved element is a capella element that is, at least, involved in an involvement relationship with the role of the element that is involved

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolvedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*involvingInvolvements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Involvement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvement)|0..*|opposite(Involvement.involved)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractPhysicalArtifact*

A physical artifact is any physical element in the physical architecture (component, port, link,...).
These artifacts will be part allocated to configuration items in the EPBS.

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*allocatorConfigurationItems*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ConfigurationItem.gif) [ConfigurationItem](https://github.com/eclipse/capella/wiki/Metamodel-epbs#-configurationitem)|0..*|derived|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractPhysicalLinkEnd*

End of a physical link

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*involvedLinks*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLink.gif) [PhysicalLink](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicallink)|0..*|derived|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *AbstractPhysicalPathLink*

the base element for building a physical path : a link between two physical interfaces

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ComponentExchangeAllocator](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchangeallocator),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*allocatedComponentExchanges*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchange.gif) [ComponentExchange](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchange)|0..*|derived|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedComponentExchangeAllocations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchangeAllocation.gif) [ComponentExchangeAllocation](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchangeallocation)|0..*||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLink.gif) PhysicalLink

the representation of the physical medium connecting two physical interfaces

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*categories*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLinkCategory.gif) [PhysicalLinkCategory](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicallinkcategory)|0..*|opposite(PhysicalLinkCategory.links)|
|linkEnds|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractPhysicalLinkEnd](https://github.com/eclipse/capella/wiki/Metamodel-cs#-abstractphysicallinkend)|2..2||
|ownedComponentExchangeFunctionalExchangeAllocations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchangeFunctionalExchangeAllocation.gif) [ComponentExchangeFunctionalExchangeAllocation](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchangefunctionalexchangeallocation)|0..*||
|ownedPhysicalLinkEnds|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLinkEnd.gif) [PhysicalLinkEnd](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicallinkend)|0..*||
|ownedPhysicalLinkRealizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLinkRealization.gif) [PhysicalLinkRealization](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicallinkrealization)|0..*||
|*realizedPhysicalLinks*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLink.gif) [PhysicalLink](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicallink)|0..*|derived|
|*realizingPhysicalLinks*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLink.gif) [PhysicalLink](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicallink)|0..*|derived|
|*sourcePhysicalPort*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPort.gif) [PhysicalPort](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalport)|0..1|derived|
|*targetPhysicalPort*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPort.gif) [PhysicalPort](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalport)|0..1|derived|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractPhysicalPathLink](https://github.com/eclipse/capella/wiki/Metamodel-cs#-abstractphysicalpathlink),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ComponentExchangeAllocator](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchangeallocator),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractPhysicalArtifact](https://github.com/eclipse/capella/wiki/Metamodel-cs#-abstractphysicalartifact),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractPathInvolvedElement](https://github.com/eclipse/capella/wiki/Metamodel-cs#-abstractpathinvolvedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolvedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvedelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*allocatedComponentExchanges*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchange.gif) [ComponentExchange](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchange)|0..*|derived|
|*allocatorConfigurationItems*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ConfigurationItem.gif) [ConfigurationItem](https://github.com/eclipse/capella/wiki/Metamodel-epbs#-configurationitem)|0..*|derived|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*involvingInvolvements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Involvement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvement)|0..*|opposite(Involvement.involved)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedComponentExchangeAllocations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchangeAllocation.gif) [ComponentExchangeAllocation](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchangeallocation)|0..*||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLinkCategory.gif) PhysicalLinkCategory


Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|links|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLink.gif) [PhysicalLink](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicallink)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLinkEnd.gif) PhysicalLinkEnd

an endpoint of a physical link

A connector end is an endpoint of a connector, which attaches the connector to a connectable element. Each connector
end is part of one connector.
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|part|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Part.gif) [Part](https://github.com/eclipse/capella/wiki/Metamodel-cs#-part)|0..1||
|port|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPort.gif) [PhysicalPort](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalport)|0..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractPhysicalLinkEnd](https://github.com/eclipse/capella/wiki/Metamodel-cs#-abstractphysicallinkend),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*involvedLinks*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLink.gif) [PhysicalLink](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicallink)|0..*|derived|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLinkRealization.gif) PhysicalLinkRealization

n/a

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Allocation](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-allocation),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||
|sourceElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||
|targetElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPath.gif) PhysicalPath

the specification of a given path of informations flowing across physical links and interfaces.

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*firstPhysicalPathInvolvements*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPathInvolvement.gif) [PhysicalPathInvolvement](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalpathinvolvement)|0..*|derived|
|involvedLinks|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractPhysicalPathLink](https://github.com/eclipse/capella/wiki/Metamodel-cs#-abstractphysicalpathlink)|0..*||
|ownedPhysicalPathInvolvements|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPathInvolvement.gif) [PhysicalPathInvolvement](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalpathinvolvement)|0..*||
|ownedPhysicalPathRealizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPathRealization.gif) [PhysicalPathRealization](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalpathrealization)|0..*||
|*realizedPhysicalPaths*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPath.gif) [PhysicalPath](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalpath)|0..*|derived|
|*realizingPhysicalPaths*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPath.gif) [PhysicalPath](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalpath)|0..*|derived|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ComponentExchangeAllocator](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchangeallocator),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractPathInvolvedElement](https://github.com/eclipse/capella/wiki/Metamodel-cs#-abstractpathinvolvedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolvedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolverElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involverelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*allocatedComponentExchanges*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchange.gif) [ComponentExchange](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchange)|0..*|derived|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*involvedInvolvements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Involvement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvement)|0..*|derived|
|*involvingInvolvements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Involvement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvement)|0..*|opposite(Involvement.involved)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedComponentExchangeAllocations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchangeAllocation.gif) [ComponentExchangeAllocation](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchangeallocation)|0..*||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPathInvolvement.gif) PhysicalPathInvolvement


Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*involvedComponent*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component)|0..1|derived|
|*involvedElement*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractPathInvolvedElement](https://github.com/eclipse/capella/wiki/Metamodel-cs#-abstractpathinvolvedelement)|0..1|involved.filter(AbstractPathInvolvedElement)|
|nextInvolvements|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPathInvolvement.gif) [PhysicalPathInvolvement](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalpathinvolvement)|0..*||
|*previousInvolvements*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPathInvolvement.gif) [PhysicalPathInvolvement](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalpathinvolvement)|0..*|derived|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Involvement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|involved|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolvedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvedelement)|1..1||
|*involver*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolverElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involverelement)|1..1|opposite(InvolverElement.involvedInvolvements)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPathReference.gif) PhysicalPathReference


Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*referencedPhysicalPath*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPath.gif) [PhysicalPath](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalpath)|0..1|involved.filter(PhysicalPath)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPathInvolvement.gif) [PhysicalPathInvolvement](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalpathinvolvement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Involvement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|involved|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolvedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvedelement)|1..1||
|*involvedComponent*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component)|0..1|derived|
|*involvedElement*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractPathInvolvedElement](https://github.com/eclipse/capella/wiki/Metamodel-cs#-abstractpathinvolvedelement)|0..1|involved.filter(AbstractPathInvolvedElement)|
|*involver*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolverElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involverelement)|1..1|opposite(InvolverElement.involvedInvolvements)|
|nextInvolvements|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPathInvolvement.gif) [PhysicalPathInvolvement](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalpathinvolvement)|0..*||
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|*previousInvolvements*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPathInvolvement.gif) [PhysicalPathInvolvement](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalpathinvolvement)|0..*|derived|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPathRealization.gif) PhysicalPathRealization

n/a

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Allocation](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-allocation),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||
|sourceElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||
|targetElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPort.gif) PhysicalPort

A port on a physical component

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*allocatedComponentPorts*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentPort.gif) [ComponentPort](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentport)|0..*|derived|
|ownedComponentPortAllocations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentPortAllocation.gif) [ComponentPortAllocation](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentportallocation)|0..*||
|ownedPhysicalPortRealizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPortRealization.gif) [PhysicalPortRealization](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalportrealization)|0..*||
|*realizedPhysicalPorts*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPort.gif) [PhysicalPort](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalport)|0..*|derived|
|*realizingPhysicalPorts*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPort.gif) [PhysicalPort](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalport)|0..*|derived|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Port](https://github.com/eclipse/capella/wiki/Metamodel-information#-port),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractPhysicalArtifact](https://github.com/eclipse/capella/wiki/Metamodel-cs#-abstractphysicalartifact),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InformationsExchanger](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-informationsexchanger),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractPhysicalLinkEnd](https://github.com/eclipse/capella/wiki/Metamodel-cs#-abstractphysicallinkend),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Property.gif) [Property](https://github.com/eclipse/capella/wiki/Metamodel-information#-property),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Feature](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-feature),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TypedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-typedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [MultiplicityElement](https://github.com/eclipse/capella/wiki/Metamodel-information#-multiplicityelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [FinalizableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-finalizableelement))*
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
|*allocatorConfigurationItems*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ConfigurationItem.gif) [ConfigurationItem](https://github.com/eclipse/capella/wiki/Metamodel-epbs#-configurationitem)|0..*|derived|
|*association*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Association.gif) [Association](https://github.com/eclipse/capella/wiki/Metamodel-information#-association)|0..1|opposite(Association.navigableMembers)|
|*incomingInformationFlows*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..*|opposite(AbstractInformationFlow.target)|
|*incomingPortAllocations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PortAllocation.gif) [PortAllocation](https://github.com/eclipse/capella/wiki/Metamodel-information#-portallocation)|0..*|incomingTraces.filter(PortAllocation)|
|*incomingPortRealizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PortRealization.gif) [PortRealization](https://github.com/eclipse/capella/wiki/Metamodel-information#-portrealization)|0..*|incomingTraces.filter(PortRealization)|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*informationFlows*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..*|derived|
|*involvedLinks*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLink.gif) [PhysicalLink](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicallink)|0..*|derived|
|*outgoingInformationFlows*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..*|opposite(AbstractInformationFlow.source)|
|*outgoingPortAllocations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PortAllocation.gif) [PortAllocation](https://github.com/eclipse/capella/wiki/Metamodel-information#-portallocation)|0..*|outgoingTraces.filter(PortAllocation)|
|*outgoingPortRealizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PortRealization.gif) [PortRealization](https://github.com/eclipse/capella/wiki/Metamodel-information#-portrealization)|0..*|outgoingTraces.filter(PortRealization)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedDefaultValue|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavalue)|0..1||
|ownedMaxCard|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NumericValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-numericvalue)|0..1||
|ownedMaxLength|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NumericValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-numericvalue)|0..1||
|ownedMaxValue|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavalue)|0..1||
|ownedMinCard|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NumericValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-numericvalue)|0..1||
|ownedMinLength|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NumericValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-numericvalue)|0..1||
|ownedMinValue|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavalue)|0..1||
|ownedNullValue|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavalue)|0..1||
|ownedPortAllocations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PortAllocation.gif) [PortAllocation](https://github.com/eclipse/capella/wiki/Metamodel-information#-portallocation)|0..*||
|ownedPortRealizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PortRealization.gif) [PortRealization](https://github.com/eclipse/capella/wiki/Metamodel-information#-portrealization)|0..*||
|ownedProtocols|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/StateMachine.gif) [StateMachine](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-statemachine)|0..*||
|providedInterfaces|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*||
|requiredInterfaces|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*||
|*type*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Type](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-type)|0..1|abstractType.filter(Type)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPortRealization.gif) PhysicalPortRealization

n/a

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Allocation](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-allocation),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||
|sourceElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||
|targetElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||

---
## ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) *ComponentPkg*

a package containing parts

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)

**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|ownedComponentExchangeCategories|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchangeCategory.gif) [ComponentExchangeCategory](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchangecategory)|0..*||
|ownedComponentExchangeRealizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchangeRealization.gif) [ComponentExchangeRealization](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchangerealization)|0..*||
|ownedComponentExchanges|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchange.gif) [ComponentExchange](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchange)|0..*||
|ownedFunctionalAllocations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentFunctionalAllocation.gif) [ComponentFunctionalAllocation](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentfunctionalallocation)|0..*||
|ownedParts|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Part.gif) [Part](https://github.com/eclipse/capella/wiki/Metamodel-cs#-part)|0..*||
|ownedPhysicalLinkCategories|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLinkCategory.gif) [PhysicalLinkCategory](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicallinkcategory)|0..*||
|ownedPhysicalLinks|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLink.gif) [PhysicalLink](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicallink)|0..*||
|ownedStateMachines|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/StateMachine.gif) [StateMachine](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-statemachine)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Structure](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-structure),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*incomingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.targetElement)|
|*outgoingTraces*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace)|0..*|opposite(AbstractTrace.sourceElement)|
|ownedPropertyValuePkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PropertyValuePkg.gif) [PropertyValuePkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-propertyvaluepkg)|0..*||

---

