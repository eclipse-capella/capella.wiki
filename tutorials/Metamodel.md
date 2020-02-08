## Retrieve type of an element

When developping an addon, knowing by heart all metamodels is not relevant, and many of us doesn't know it either.

To manipulate or create an element with a simple API, you just need to know its type. 
It is often displayed on the top left of Property views when you click on an element.

With its type, for instance, a `PhysicalFunction`, you will be able to retrieve its sub functions `((PhysicalFunction)function).getOwnedFunctions()`.


To create a `PhysicalFunction`, you will need to know from which metamodel part it is defined. Using `Open Type` wizard with `Ctrl+Shift+T` and writing the type, you will find its metamodel.

For instance, with `PhysicalFunction`, you will see org.polarsys.capella.xxx.**pa**.PhysicalFunction, meaning it is coming from `pa` metamodel (Physical Architecture)

Using **Pa**Factory, you will have access to `PaFactory.eINSTANCE.createPhysicalFunction()` allowing you to create a Physical Function. 

> To open Open Type wizard, you have to be in Capella Studio, Eclipse development platform or at least within Capella with Java features enabled (see [Development Environment](https://github.com/eclipse/capella/wiki/Development-Environment))

> Don't forget to add some dependencies to your plugin, at least `org.polarsys.capella.core.model.helpers` `org.polarsys.capella.core.model.handler` will do the job.

## Metamodels

| Usage Name  | ePackage Name | Java ePackage | Java eFactory  | Bundle |
|---|---|---|---|---|
Capella Modeller  | capellamodeller  | CapellamodellerPackage  | CapellamodellerFactory  | [org.polarsys.capella.core.data.gen](https://github.com/eclipse/capella/tree/master/core/plugins/org.polarsys.capella.core.data.gen)
Capella Core  | capellacore  | CapellacorePackage  | CapellacoreFactory  | [org.polarsys.capella.core.data.gen](https://github.com/eclipse/capella/tree/master/core/plugins/org.polarsys.capella.core.data.gen)
Capella Common  | capellacommon  | CapellacommonPackage  | CapellacommonFactory  | [org.polarsys.capella.core.data.gen](https://github.com/eclipse/capella/tree/master/core/plugins/org.polarsys.capella.core.data.gen)
Composite Structure  | cs  | CsPackage  | CsFactory  | [org.polarsys.capella.core.data.gen](https://github.com/eclipse/capella/tree/master/core/plugins/org.polarsys.capella.core.data.gen)
Operational Analysis  | oa  | OaPackage  | OaFactory  | [org.polarsys.capella.core.data.gen](https://github.com/eclipse/capella/tree/master/core/plugins/org.polarsys.capella.core.data.gen)
System Analysis  | ctx  | CtxPackage  | CtxFactory  | [org.polarsys.capella.core.data.gen](https://github.com/eclipse/capella/tree/master/core/plugins/org.polarsys.capella.core.data.gen)
Logical Architecture  | la  | LaPackage  | LaFactory  | [org.polarsys.capella.core.data.gen](https://github.com/eclipse/capella/tree/master/core/plugins/org.polarsys.capella.core.data.gen)
Physical Architecture  | pa  | PaPackage  | PaFactory  | [org.polarsys.capella.core.data.gen](https://github.com/eclipse/capella/tree/master/core/plugins/org.polarsys.capella.core.data.gen)
Deployment  | deployment  | DeploymentPackage  | DeploymentFactory  | [org.polarsys.capella.core.data.gen](https://github.com/eclipse/capella/tree/master/core/plugins/org.polarsys.capella.core.data.gen)
EPBS  | epbs  | EpbsPackage  | EpbsFactory  | [org.polarsys.capella.core.data.gen](https://github.com/eclipse/capella/tree/master/core/plugins/org.polarsys.capella.core.data.gen)
Functional Analysis  | fa  | FaPackage  | FaFactory  | [org.polarsys.capella.core.data.gen](https://github.com/eclipse/capella/tree/master/core/plugins/org.polarsys.capella.core.data.gen)
Shared Model  | sharedmodel  | SharedmodelPackage  | SharedmodelFactory  | [org.polarsys.capella.core.data.gen](https://github.com/eclipse/capella/tree/master/core/plugins/org.polarsys.capella.core.data.gen)
Requirement  | requirement  | RequirementPackage  | RequirementFactory  | [org.polarsys.capella.core.data.gen](https://github.com/eclipse/capella/tree/master/core/plugins/org.polarsys.capella.core.data.gen)
Interaction  | interaction  | InteractionPackage  | InteractionFactory  | [org.polarsys.capella.core.data.gen](https://github.com/eclipse/capella/tree/master/core/plugins/org.polarsys.capella.core.data.gen)
Information  | information  | InformationPackage  | InformationFactory  | [org.polarsys.capella.core.data.gen](https://github.com/eclipse/capella/tree/master/core/plugins/org.polarsys.capella.core.data.gen)
Communication  | communication  | CommunicationPackage  | CommunicationFactory  | [org.polarsys.capella.core.data.gen](https://github.com/eclipse/capella/tree/master/core/plugins/org.polarsys.capella.core.data.gen)
Data Type  | datatype  | DatatypePackage  | DatatypeFactory  | [org.polarsys.capella.core.data.gen](https://github.com/eclipse/capella/tree/master/core/plugins/org.polarsys.capella.core.data.gen)
Data Value  | datavalue  | DatavaluePackage  | DatavalueFactory  | [org.polarsys.capella.core.data.gen](https://github.com/eclipse/capella/tree/master/core/plugins/org.polarsys.capella.core.data.gen)
Modelling Core  | modellingcore  | ModellingcorePackage  | ModellingcoreFactory  | [org.polarsys.capella.common.data.core.gen](https://github.com/eclipse/capella/tree/master/common/plugins/org.polarsys.capella.common.data.core.gen)
Behavior  | behavior  | BehaviorPackage  | BehaviorFactory  | [org.polarsys.capella.common.data.behavior.gen](https://github.com/eclipse/capella/tree/master/common/plugins/org.polarsys.capella.common.data.behavior.gen)
Activity  | activity  | ActivityPackage  | ActivityFactory  | [org.polarsys.capella.common.data.activity.gen](https://github.com/eclipse/capella/tree/master/common/plugins/org.polarsys.capella.common.data.activity.gen)
Replicable Elements  | Re  | RePackage  | ReFactory  | [org.polarsys.capella.common.re.gen](https://github.com/eclipse/capella/tree/master/common/plugins/org.polarsys.capella.common.re.gen)
Libraries  | libraries  | LibrariesPackage  | LibrariesFactory  | [org.polarsys.capella.common.libraries.gen](https://github.com/eclipse/capella/tree/master/common/plugins/org.polarsys.capella.common.libraries.gen)



## Getting the Metamodel

Metamodel are defined in ecore files located under given plugins/model folder.
