# ![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj@2x.png) ctx
SystemAnalysis aims at defining the system context analysis modelling language. It is named ContextArchitecture due to MDSysE naming inheritance.

## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemAnalysis.gif) SystemAnalysis

Model describing functional and non-functional issues - functions & related items - associated to (created during) a modelling phase

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)



**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*allocatedOperationalAnalyses*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/OperationalAnalysis.gif) [OperationalAnalysis](https://github.com/eclipse/capella/wiki/Metamodel-oa#-operationalanalysis)|0..*|allocatedArchitectures.filter(OperationalAnalysis)|
|*allocatedOperationalAnalysisRealizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/OperationalAnalysisRealization.gif) [OperationalAnalysisRealization](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-operationalanalysisrealization)|0..*|provisionedArchitectureAllocations.filter(OperationalAnalysisRealization)|
|*allocatingLogicalArchitectures*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/LogicalArchitecture.gif) [LogicalArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-la#-logicalarchitecture)|0..*|allocatingArchitectures.filter(LogicalArchitecture)|
|*containedCapabilityPkg*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CapabilityPkg.gif) [CapabilityPkg](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-capabilitypkg)|0..1|ownedAbstractCapabilityPkg.filter(CapabilityPkg)|
|*containedSystemFunctionPkg*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemFunctionPkg.gif) [SystemFunctionPkg](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemfunctionpkg)|0..1|ownedFunctionPkg.filter(SystemFunctionPkg)|
|ownedMissionPkg|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/MissionPkg.gif) [MissionPkg](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-missionpkg)|0..1||
|ownedOperationalAnalysisRealizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/OperationalAnalysisRealization.gif) [OperationalAnalysisRealization](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-operationalanalysisrealization)|0..*||
|ownedSystemComponentPkg|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemComponentPkg.gif) [SystemComponentPkg](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemcomponentpkg)|0..1||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ComponentArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-cs#-componentarchitecture),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [BlockArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-cs#-blockarchitecture),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunctionalArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunctionalarchitecture),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModellingArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-modellingarchitecture),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Structure](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-structure))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*allocatedArchitectures*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [BlockArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-cs#-blockarchitecture)|0..*|provisionedArchitectureAllocations.allocatedArchitecture.filter(BlockArchitecture)|
|*allocatingArchitectures*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [BlockArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-cs#-blockarchitecture)|0..*|provisioningArchitectureAllocations.allocatingArchitecture.filter(BlockArchitecture)|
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
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemFunction.gif) SystemFunction

Function at System level

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)



**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*allocatingSystemComponents*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemComponent.gif) [SystemComponent](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemcomponent)|0..*|derived|
|*childrenSystemFunctions*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemFunction.gif) [SystemFunction](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemfunction)|0..*|subFunctions.filter(SystemFunction)|
|*containedSystemFunctions*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemFunction.gif) [SystemFunction](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemfunction)|0..*|ownedFunctions.filter(SystemFunction)|
|ownedSystemFunctionPkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemFunctionPkg.gif) [SystemFunctionPkg](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemfunctionpkg)|0..*||
|*realizedOperationalActivities*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/OperationalActivity.gif) [OperationalActivity](https://github.com/eclipse/capella/wiki/Metamodel-oa#-operationalactivity)|0..*|outFunctionRealizations.allocatedFunction.filter(OperationalActivity)|
|*realizingLogicalFunctions*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/LogicalFunction.gif) [LogicalFunction](https://github.com/eclipse/capella/wiki/Metamodel-la#-logicalfunction)|0..*|inFunctionRealizations.allocatingFunction.filter(LogicalFunction)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolvedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInstance](https://github.com/eclipse/capella/wiki/Metamodel-information#-abstractinstance),![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Property.gif) [Property](https://github.com/eclipse/capella/wiki/Metamodel-information#-property),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Feature](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-feature),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TypedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-typedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [MultiplicityElement](https://github.com/eclipse/capella/wiki/Metamodel-information#-multiplicityelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [FinalizableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-finalizableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunctionalChainContainer](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunctionalchaincontainer),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CallBehaviorAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-callbehavioraction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CallAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-callaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvocationAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-invocationaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractAction](https://github.com/eclipse/capella/wiki/Metamodel-activity#-abstractaction),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExecutableNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-executablenode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityNode](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitynode),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractEvent](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractevent),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype))*
|Attribute|Type|Range|
|--|--|--|
|aggregationKind|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [AggregationKind](https://github.com/eclipse/capella/wiki/Metamodel-information#-aggregationkind)|0..1|
|condition|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EString](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-estring)|0..1|
|final|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|isAbstract|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|isDerived|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|isPartOfKey|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|isReadOnly|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|isStatic|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|kind|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [FunctionKind](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionkind)|0..1|
|maxInclusive|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|minInclusive|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|ordered|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|unique|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|visibility|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EEnum.gif) [VisibilityKind](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-visibilitykind)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|abstractType|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|
|*allocationBlocks*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunctionalBlock](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunctionalblock)|0..*|componentFunctionalAllocations.block.filter(AbstractFunctionalBlock)|
|arguments|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-inputpin)|0..*||
|*association*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Association.gif) [Association](https://github.com/eclipse/capella/wiki/Metamodel-information#-association)|0..1|opposite(Association.navigableMembers)|
|availableInStates|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/State.gif) [State](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-state)|0..*||
|behavior|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractBehavior](https://github.com/eclipse/capella/wiki/Metamodel-behavior#-abstractbehavior)|0..1||
|*componentFunctionalAllocations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentFunctionalAllocation.gif) [ComponentFunctionalAllocation](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentfunctionalallocation)|0..*|incomingTraces.filter(ComponentFunctionalAllocation)|
|context|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype)|0..1||
|*inActivityPartition*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityPartition](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activitypartition)|0..1|opposite(ActivityPartition.ownedNodes)|
|*incoming*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|*inFunctionRealizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionRealization.gif) [FunctionRealization](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionrealization)|0..*|incomingTraces.filter(FunctionRealization)|
|*inInterruptibleRegion*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|inputs|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-inputpin)|0..*||
|*inStructuredNode*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterruptibleActivityRegion](https://github.com/eclipse/capella/wiki/Metamodel-activity#-interruptibleactivityregion)|0..1|opposite(InterruptibleActivityRegion.ownedNodes)|
|*involvingCapabilities*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Capability.gif) [Capability](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-capability)|0..*|derived|
|*involvingCapabilityRealizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CapabilityRealization.gif) [CapabilityRealization](https://github.com/eclipse/capella/wiki/Metamodel-la#-capabilityrealization)|0..*|derived|
|*involvingFunctionalChains*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionalChain.gif) [FunctionalChain](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionalchain)|0..*|derived|
|*involvingInvolvements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Involvement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvement)|0..*|opposite(Involvement.involved)|
|*linkedStateMachine*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/StateMachine.gif) [StateMachine](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-statemachine)|0..1|behavior.filter(StateMachine)|
|localPostcondition|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..1||
|localPrecondition|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractConstraint](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractconstraint)|0..1||
|*outFunctionRealizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionRealization.gif) [FunctionRealization](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionrealization)|0..*|outgoingTraces.filter(FunctionRealization)|
|*outgoing*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ActivityEdge](https://github.com/eclipse/capella/wiki/Metamodel-activity#-activityedge)|0..*|derived|
|outputs|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [OutputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-outputpin)|0..*||
|ownedDefaultValue|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavalue)|0..1||
|ownedFunctionalChains|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionalChain.gif) [FunctionalChain](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionalchain)|0..*||
|ownedFunctionalExchanges|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionalExchange.gif) [FunctionalExchange](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionalexchange)|0..*||
|ownedFunctionRealizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionRealization.gif) [FunctionRealization](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionrealization)|0..*||
|ownedFunctions|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction)|0..*||
|ownedHandlers|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ExceptionHandler](https://github.com/eclipse/capella/wiki/Metamodel-activity#-exceptionhandler)|0..*||
|ownedMaxCard|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NumericValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-numericvalue)|0..1||
|ownedMaxLength|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NumericValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-numericvalue)|0..1||
|ownedMaxValue|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavalue)|0..1||
|ownedMinCard|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NumericValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-numericvalue)|0..1||
|ownedMinLength|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NumericValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-numericvalue)|0..1||
|ownedMinValue|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavalue)|0..1||
|ownedNullValue|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [DataValue](https://github.com/eclipse/capella/wiki/Metamodel-datavalue#-datavalue)|0..1||
|*representingInstanceRoles*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InstanceRole.gif) [InstanceRole](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-instancerole)|0..*|opposite(InstanceRole.representedInstance)|
|results|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [OutputPin](https://github.com/eclipse/capella/wiki/Metamodel-activity#-outputpin)|0..*||
|*subFunctions*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction)|0..*|derived|
|*type*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Type](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-type)|0..1|abstractType.filter(Type)|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemFunctionPkg.gif) SystemFunctionPkg

a container for System Functions

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)



**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|ownedSystemFunctionPkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemFunctionPkg.gif) [SystemFunctionPkg](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemfunctionpkg)|0..*||
|ownedSystemFunctions|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemFunction.gif) [SystemFunction](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemfunction)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [FunctionPkg](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionpkg),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Structure](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-structure))*

|Reference|Type|Range|Value|
|--|--|--|--|
|ownedCategories|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ExchangeCategory.gif) [ExchangeCategory](https://github.com/eclipse/capella/wiki/Metamodel-fa#-exchangecategory)|0..*||
|ownedPropertyValuePkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PropertyValuePkg.gif) [PropertyValuePkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-propertyvaluepkg)|0..*||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemCommunicationHook.gif) SystemCommunicationHook

an endpoint of a relationship between the System and external actors

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)



**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|communication|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemCommunication.gif) [SystemCommunication](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemcommunication)|0..1||
|type|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component)|0..1||


---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemCommunication.gif) SystemCommunication

a communication relationship between the System (seen as a black box) and some external entities (typically Actors)

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)



**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|ends|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemCommunicationHook.gif) [SystemCommunicationHook](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemcommunicationhook)|2..2||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship))*

|Reference|Type|Range|Value|
|--|--|--|--|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CapabilityInvolvement.gif) CapabilityInvolvement

Link between a system component and a system capability that means the system component is involved in the capability

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)



**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*capability*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Capability.gif) [Capability](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-capability)|1..1|involver.filter(Capability)|
|*systemComponent*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemComponent.gif) [SystemComponent](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemcomponent)|1..1|involved.filter(SystemComponent)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Involvement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship))*

|Reference|Type|Range|Value|
|--|--|--|--|
|involved|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolvedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvedelement)|1..1||
|*involver*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolverElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involverelement)|1..1|opposite(InvolverElement.involvedInvolvements)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/MissionInvolvement.gif) MissionInvolvement

Link between a system component and a system mission that means the system component is involved in the mission

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)



**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*mission*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Mission.gif) [Mission](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-mission)|1..1|involver.filter(Mission)|
|*systemComponent*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemComponent.gif) [SystemComponent](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemcomponent)|1..1|involved.filter(SystemComponent)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Involvement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship))*

|Reference|Type|Range|Value|
|--|--|--|--|
|involved|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolvedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvedelement)|1..1||
|*involver*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolverElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involverelement)|1..1|opposite(InvolverElement.involvedInvolvements)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Mission.gif) Mission

Operational goal. It must be satisfied by usage of System capabilities.

A mission can be compared to a UML UseCase : A use case is the specification of a set of actions performed by a system, which yields an observable result that is,
typically, of value for one or more actors or other stakeholders of the system.
[source: UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)



**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*exploitedCapabilities*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Capability.gif) [Capability](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-capability)|0..*|ownedCapabilityExploitations.capability.filter(Capability)|
|*involvedSystemComponents*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemComponent.gif) [SystemComponent](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemcomponent)|0..*|derived|
|ownedCapabilityExploitations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CapabilityExploitation.gif) [CapabilityExploitation](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-capabilityexploitation)|0..*||
|ownedMissionInvolvements|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/MissionInvolvement.gif) [MissionInvolvement](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-missioninvolvement)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolverElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involverelement))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*involvedInvolvements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Involvement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvement)|0..*|derived|

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/MissionPkg.gif) MissionPkg

Package that contains system missions

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)



**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|ownedMissionPkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/MissionPkg.gif) [MissionPkg](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-missionpkg)|0..*||
|ownedMissions|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Mission.gif) [Mission](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-mission)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Structure](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-structure))*

|Reference|Type|Range|Value|
|--|--|--|--|
|ownedPropertyValuePkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PropertyValuePkg.gif) [PropertyValuePkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-propertyvaluepkg)|0..*||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Capability.gif) Capability

Ability of an organisation, system or process to provide a service that supports the achievement of high-level operational goals

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)



**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|*involvedSystemComponents*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemComponent.gif) [SystemComponent](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemcomponent)|0..*|derived|
|ownedCapabilityInvolvements|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CapabilityInvolvement.gif) [CapabilityInvolvement](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-capabilityinvolvement)|0..*||
|*purposeMissions*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Mission.gif) [Mission](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-mission)|0..*|purposes.mission.filter(Mission)|
|*purposes*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CapabilityExploitation.gif) [CapabilityExploitation](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-capabilityexploitation)|0..*|opposite(CapabilityExploitation.capability)|
|*realizedOperationalCapabilities*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/OperationalCapability.gif) [OperationalCapability](https://github.com/eclipse/capella/wiki/Metamodel-oa#-operationalcapability)|0..*|derived|
|*realizingCapabilityRealizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CapabilityRealization.gif) [CapabilityRealization](https://github.com/eclipse/capella/wiki/Metamodel-la#-capabilityrealization)|0..*|derived|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Structure](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-structure),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolverElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involverelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunctionalChainContainer](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunctionalchaincontainer))*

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
|*involvedInvolvements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Involvement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvement)|0..*|derived|
|*outgoingCapabilityAllocation*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityRealization.gif) [AbstractCapabilityRealization](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapabilityrealization)|0..*|outgoingTraces.filter(AbstractCapabilityRealization)|
|ownedAbstractCapabilityRealizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityRealization.gif) [AbstractCapabilityRealization](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapabilityrealization)|0..*||
|ownedAbstractFunctionAbstractCapabilityInvolvements|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractFunctionAbstractCapabilityInvolvement.gif) [AbstractFunctionAbstractCapabilityInvolvement](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractfunctionabstractcapabilityinvolvement)|0..*||
|ownedFunctionalChainAbstractCapabilityInvolvements|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionalChainAbstractCapabilityInvolvement.gif) [FunctionalChainAbstractCapabilityInvolvement](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-functionalchainabstractcapabilityinvolvement)|0..*||
|ownedFunctionalChains|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/FunctionalChain.gif) [FunctionalChain](https://github.com/eclipse/capella/wiki/Metamodel-fa#-functionalchain)|0..*||
|ownedPropertyValuePkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PropertyValuePkg.gif) [PropertyValuePkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-propertyvaluepkg)|0..*||
|ownedScenarios|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Scenario.gif) [Scenario](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-scenario)|0..*||
|postCondition|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Constraint.gif) [Constraint](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-constraint)|0..1||
|preCondition|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Constraint.gif) [Constraint](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-constraint)|0..1||
|*sub*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|0..*|subGeneralizations.sub.filter(AbstractCapability)|
|*subGeneralizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityGeneralization.gif) [AbstractCapabilityGeneralization](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapabilitygeneralization)|0..*|opposite(AbstractCapabilityGeneralization.^super)|
|*super*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapability](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapability)|0..*|superGeneralizations.^super.filter(AbstractCapability)|
|superGeneralizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/AbstractCapabilityGeneralization.gif) [AbstractCapabilityGeneralization](https://github.com/eclipse/capella/wiki/Metamodel-interaction#-abstractcapabilitygeneralization)|0..*||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CapabilityExploitation.gif) CapabilityExploitation

a relationship between a mission and a capability that it exploits

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)



**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|capability|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Capability.gif) [Capability](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-capability)|1..1||
|*mission*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Mission.gif) [Mission](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-mission)|1..1|opposite(Mission.ownedCapabilityExploitations)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship))*

|Reference|Type|Range|Value|
|--|--|--|--|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CapabilityPkg.gif) CapabilityPkg

Package that contains system capabilities

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)



**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|ownedCapabilities|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Capability.gif) [Capability](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-capability)|0..*||
|ownedCapabilityPkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CapabilityPkg.gif) [CapabilityPkg](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-capabilitypkg)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapabilityPkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-abstractcapabilitypkg),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Structure](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-structure))*

|Reference|Type|Range|Value|
|--|--|--|--|
|ownedPropertyValuePkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PropertyValuePkg.gif) [PropertyValuePkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-propertyvaluepkg)|0..*||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/OperationalAnalysisRealization.gif) OperationalAnalysisRealization

Realization link betwen a system analysis and an operational analysis


Realization is a specialized abstraction relationship between two sets of model elements, one representing a specification
(the supplier) and the other represents an implementation of the latter (the client). Realization can be used to model
stepwise refinement, optimizations, transformations, templates, model synthesis, framework composition, etc.
[source:UML superstructure v2.2]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)




**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ArchitectureAllocation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-architectureallocation),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Allocation](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-allocation),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Relationship](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-relationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractRelationship](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractrelationship),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTrace](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttrace))*

|Reference|Type|Range|Value|
|--|--|--|--|
|*allocatedArchitecture*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [BlockArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-cs#-blockarchitecture)|1..1|targetElement.filter(BlockArchitecture)|
|*allocatingArchitecture*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [BlockArchitecture](https://github.com/eclipse/capella/wiki/Metamodel-cs#-blockarchitecture)|1..1|sourceElement.filter(BlockArchitecture)|
|realizedFlow|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractInformationFlow](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractinformationflow)|0..1||
|sourceElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||
|targetElement|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement)|1..1||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemComponentPkg.gif) SystemComponentPkg

a package containing System Components

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)



**Specific fields**

|Reference|Type|Range|Value|
|--|--|--|--|
|ownedSystemComponentPkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemComponentPkg.gif) [SystemComponentPkg](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemcomponentpkg)|0..*||
|ownedSystemComponents|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemComponent.gif) [SystemComponent](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemcomponent)|0..*||


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ComponentPkg](https://github.com/eclipse/capella/wiki/Metamodel-cs#-componentpkg),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Structure](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-structure))*

|Reference|Type|Range|Value|
|--|--|--|--|
|ownedComponentExchangeCategories|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchangeCategory.gif) [ComponentExchangeCategory](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchangecategory)|0..*||
|ownedComponentExchangeRealizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchangeRealization.gif) [ComponentExchangeRealization](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchangerealization)|0..*||
|ownedComponentExchanges|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchange.gif) [ComponentExchange](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchange)|0..*||
|ownedFunctionalAllocations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentFunctionalAllocation.gif) [ComponentFunctionalAllocation](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentfunctionalallocation)|0..*||
|ownedParts|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Part.gif) [Part](https://github.com/eclipse/capella/wiki/Metamodel-cs#-part)|0..*||
|ownedPhysicalLinkCategories|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLinkCategory.gif) [PhysicalLinkCategory](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicallinkcategory)|0..*||
|ownedPhysicalLinks|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLink.gif) [PhysicalLink](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicallink)|0..*||
|ownedPropertyValuePkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PropertyValuePkg.gif) [PropertyValuePkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-propertyvaluepkg)|0..*||
|ownedStateMachines|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/StateMachine.gif) [StateMachine](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-statemachine)|0..*||

---
## ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemComponent.gif) SystemComponent

An entity, with discrete structure within the system, that interacts with other Components of the system, thereby contributing at its lowest level to the system properties and characteristics.
[source: Sys EM , ISO/IEC CD 15288]

Common Types: ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractNamedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstractnamedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModelElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-modelelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Namespace](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namespace),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [NamedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-namedelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CapellaElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-capellaelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TraceableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-traceableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [PublishableElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-publishableelement)



**Specific fields**
|Attribute|Type|Range|
|--|--|--|
|dataComponent|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|*allocatedSystemFunctions*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemFunction.gif) [SystemFunction](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemfunction)|0..*|allocatedFunctions.filter(SystemFunction)|
|*capabilityInvolvements*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CapabilityInvolvement.gif) [CapabilityInvolvement](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-capabilityinvolvement)|0..*|derived|
|dataType|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Classifier](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-classifier)|0..*||
|*involvingCapabilities*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Capability.gif) [Capability](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-capability)|0..*|derived|
|*involvingMissions*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Mission.gif) [Mission](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-mission)|0..*|derived|
|*missionInvolvements*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/MissionInvolvement.gif) [MissionInvolvement](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-missioninvolvement)|0..*|involvingInvolvements.filter(MissionInvolvement)|
|ownedSystemComponentPkgs|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemComponentPkg.gif) [SystemComponentPkg](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemcomponentpkg)|0..*||
|ownedSystemComponents|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/SystemComponent.gif) [SystemComponent](https://github.com/eclipse/capella/wiki/Metamodel-ctx#-systemcomponent)|0..*||
|*realizedEntities*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Entity.gif) [Entity](https://github.com/eclipse/capella/wiki/Metamodel-oa#-entity)|0..*|realizingComponents.filter(Entity)|
|*realizingLogicalComponents*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/LogicalComponent.gif) [LogicalComponent](https://github.com/eclipse/capella/wiki/Metamodel-la#-logicalcomponent)|0..*|realizingComponents.filter(LogicalComponent)|


**Inherited fields** *(from ![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Block](https://github.com/eclipse/capella/wiki/Metamodel-cs#-block),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [ModellingBlock](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-modellingblock),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Type](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-type),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractType](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttype),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunctionalBlock](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunctionalblock),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Classifier](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-classifier),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterfaceAllocator](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceallocator),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [CommunicationLinkExchanger](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlinkexchanger),![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InvolvedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvedelement))*
|Attribute|Type|Range|
|--|--|--|
|abstract|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|0..1|
|actor|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|1..1|
|human|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EDataType.gif) [EBoolean](https://github.com/eclipse/capella/wiki/Metamodel-ecore#-eboolean)|1..1|


|Reference|Type|Range|Value|
|--|--|--|--|
|*abstractTypedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractTypedElement](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore#-abstracttypedelement)|0..*|opposite(AbstractTypedElement.abstractType)|
|*access*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*acquire*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*allocatedFunctions*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractFunction](https://github.com/eclipse/capella/wiki/Metamodel-fa#-abstractfunction)|0..*|functionalAllocations.function.filter(AbstractFunction)|
|*allocatedInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|provisionedInterfaceAllocations.allocatedInterface.filter(Interface)|
|*call*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*consume*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*containedComponentPorts*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentPort.gif) [ComponentPort](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentport)|0..*|ownedFeatures.filter(ComponentPort)|
|*containedParts*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Part.gif) [Part](https://github.com/eclipse/capella/wiki/Metamodel-cs#-part)|0..*|ownedFeatures.filter(Part)|
|*containedPhysicalPorts*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPort.gif) [PhysicalPort](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalport)|0..*|ownedFeatures.filter(PhysicalPort)|
|*containedProperties*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Property.gif) [Property](https://github.com/eclipse/capella/wiki/Metamodel-information#-property)|0..*|ownedFeatures.filter(Property)|
|*execute*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*functionalAllocations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentFunctionalAllocation.gif) [ComponentFunctionalAllocation](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentfunctionalallocation)|0..*|outgoingTraces.filter(ComponentFunctionalAllocation)|
|*implementedInterfaceLinks*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfaceImplementation.gif) [InterfaceImplementation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceimplementation)|0..*|ownedInterfaceImplementations.filter(InterfaceImplementation)|
|*implementedInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|implementedInterfaceLinks.implementedInterface.filter(Interface)|
|*involvingInvolvements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Involvement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-involvement)|0..*|opposite(Involvement.involved)|
|ownedAbstractCapabilityPkg|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [AbstractCapabilityPkg](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-abstractcapabilitypkg)|0..1||
|ownedCommunicationLinks|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*||
|ownedComponentExchangeCategories|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchangeCategory.gif) [ComponentExchangeCategory](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchangecategory)|0..*||
|ownedComponentExchanges|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentExchange.gif) [ComponentExchange](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentexchange)|0..*||
|ownedComponentRealizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentRealization.gif) [ComponentRealization](https://github.com/eclipse/capella/wiki/Metamodel-cs#-componentrealization)|0..*||
|ownedDataPkg|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/DataPkg.gif) [DataPkg](https://github.com/eclipse/capella/wiki/Metamodel-information#-datapkg)|0..1||
|ownedFeatures|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Feature](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-feature)|0..*||
|ownedFunctionalAllocation|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/ComponentFunctionalAllocation.gif) [ComponentFunctionalAllocation](https://github.com/eclipse/capella/wiki/Metamodel-fa#-componentfunctionalallocation)|0..*||
|ownedGeneralizations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*||
|ownedInterfaceAllocations|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterfaceAllocation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceallocation)|0..*||
|ownedInterfaceImplementations|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfaceImplementation.gif) [InterfaceImplementation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceimplementation)|0..*||
|ownedInterfacePkg|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfacePkg.gif) [InterfacePkg](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfacepkg)|0..1||
|ownedInterfaceUses|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfaceUse.gif) [InterfaceUse](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceuse)|0..*||
|ownedPhysicalLinkCategories|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLinkCategory.gif) [PhysicalLinkCategory](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicallinkcategory)|0..*||
|ownedPhysicalLinks|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalLink.gif) [PhysicalLink](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicallink)|0..*||
|ownedPhysicalPath|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalPath.gif) [PhysicalPath](https://github.com/eclipse/capella/wiki/Metamodel-cs#-physicalpath)|0..*||
|ownedStateMachines|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/StateMachine.gif) [StateMachine](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-statemachine)|0..*||
|*produce*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*providedInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|containedComponentPorts.providedInterfaces.filter(Interface)|
|*provisionedInterfaceAllocations*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [InterfaceAllocation](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceallocation)|0..*|outgoingTraces.filter(InterfaceAllocation)|
|*realizedComponents*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component)|0..*|derived|
|*realizingComponents*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [Component](https://github.com/eclipse/capella/wiki/Metamodel-cs#-component)|0..*|derived|
|*receive*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*representingParts*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Part.gif) [Part](https://github.com/eclipse/capella/wiki/Metamodel-cs#-part)|0..*|typedElements.filter(Part)|
|*requiredInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|containedComponentPorts.requiredInterfaces.filter(Interface)|
|*send*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*sub*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement)|0..*|subGeneralizations.sub.filter(GeneralizableElement)|
|*subGeneralizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*|opposite(Generalization.^super)|
|*super*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [GeneralizableElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalizableelement)|0..*|superGeneralizations.^super.filter(GeneralizableElement)|
|*superGeneralizations*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Generalization.gif) [Generalization](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-generalization)|0..*|opposite(Generalization.sub)|
|*transmit*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|
|*typedElements*|![](https://raw.githubusercontent.com/kchobantonov/org.eclipse.emf/master/plugins/org.eclipse.emf.ecore.edit/icons/full/obj16/EClass.gif) [TypedElement](https://github.com/eclipse/capella/wiki/Metamodel-capellacore#-typedelement)|0..*|abstractTypedElements.filter(TypedElement)|
|*usedInterfaceLinks*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/InterfaceUse.gif) [InterfaceUse](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interfaceuse)|0..*|ownedInterfaceUses.filter(InterfaceUse)|
|*usedInterfaces*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Interface.gif) [Interface](https://github.com/eclipse/capella/wiki/Metamodel-cs#-interface)|0..*|usedInterfaceLinks.usedInterface.filter(Interface)|
|*write*|![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/CommunicationLink.gif) [CommunicationLink](https://github.com/eclipse/capella/wiki/Metamodel-communication#-communicationlink)|0..*|derived|

---

