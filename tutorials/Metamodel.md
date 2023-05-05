## Retrieve type of an element

When developping an addon, knowing by heart all metamodels is not relevant, and many of us doesn't know it either.

To manipulate or create an element with a simple API, you just need to know its type. 
It is often displayed on the top left of Property views when you click on an element.

With its type, for instance, a `PhysicalFunction`, you will be able to retrieve its sub functions `((PhysicalFunction)function).getOwnedFunctions()`.


To create a `PhysicalFunction`, you will need to know from which metamodel part it is defined. Using `Open Type` wizard with `Ctrl+Shift+T` and writing the type, you will find its metamodel.

For instance, with `PhysicalFunction`, you will see org.polarsys.capella.xxx.**pa**.PhysicalFunction, meaning it is coming from `pa` metamodel (Physical Architecture)

Using **Pa**Factory, you will have access to `PaFactory.eINSTANCE.createPhysicalFunction()` allowing you to create a Physical Function. 

> To open Open Type wizard, you have to be in Capella Studio, Eclipse development platform or at least within Capella with Java features enabled (see [Development Environment](https://github.com/eclipse/capella/wiki/Development-Environment))  (Make sure you have the view `Package Explorer` active and not the `Project Explorer`)

> Don't forget to add some dependencies to your plugin, at least `org.polarsys.capella.core.model.helpers` `org.polarsys.capella.core.model.handler` will do the job.

## Browse Metamodels

See [Glossary section on the User Manual](https://github.com/eclipse/capella/wiki/User-manual#online-version)

Click onto the link belows to access to online documentation about detailled API concepts. *(notice that some concepts on Metamodel are not tooled-up within Capella or can be deprecated)*

> (exemple: 
![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/LogicalFunction.gif) [LogicalFunction](https://github.com/eclipse/capella/wiki/Metamodel-la#-logicalfunction) - 
![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/PhysicalComponent.gif) [PhysicalComponent](https://github.com/eclipse/capella/wiki/Metamodel-pa#-physicalcomponent) - 
![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/Class.gif) [Class](https://github.com/eclipse/capella/wiki/Metamodel-information#-class) - ![](https://raw.githubusercontent.com/eclipse/capella/master/core/plugins/org.polarsys.capella.core.data.res.edit/icons/full/obj16/StateMachine.gif) [StateMachine](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon#-statemachine))

| Name  | Package prefix | Java ePackage | Java eFactory |
|---|---|---|---|
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Capella Modeller](https://github.com/eclipse/capella/wiki/Metamodel-capellamodeller)  | capellamodeller  | CapellamodellerPackage | CapellamodellerFactory |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Capella Core](https://github.com/eclipse/capella/wiki/Metamodel-capellacore)  | capellacore  | CapellacorePackage  | CapellacoreFactory |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Capella Common](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon)  | capellacommon  | CapellacommonPackage  | CapellacommonFactory |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Composite Structure](https://github.com/eclipse/capella/wiki/Metamodel-cs)  | cs  | CsPackage  | CsFactory |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Operational Analysis](https://github.com/eclipse/capella/wiki/Metamodel-oa)  | oa  | OaPackage  | OaFactory |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [System Analysis](https://github.com/eclipse/capella/wiki/Metamodel-ctx)  | ctx  | CtxPackage  | CtxFactory |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Logical Architecture](https://github.com/eclipse/capella/wiki/Metamodel-la)  | la  | LaPackage  | LaFactory |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Physical Architecture](https://github.com/eclipse/capella/wiki/Metamodel-pa)  | pa  | PaPackage  | PaFactory |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Deployment](https://github.com/eclipse/capella/wiki/Metamodel-deployment)  | deployment  | DeploymentPackage  | DeploymentFactory  |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [EPBS](https://github.com/eclipse/capella/wiki/Metamodel-epbs)  | epbs  | EpbsPackage  | EpbsFactory  |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Functional Analysis](https://github.com/eclipse/capella/wiki/Metamodel-fa)  | fa  | FaPackage  | FaFactory  |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Shared Model](https://github.com/eclipse/capella/wiki/Metamodel-sharedmodel)  | sharedmodel  | SharedmodelPackage  | SharedmodelFactory  |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Requirement](https://github.com/eclipse/capella/wiki/Metamodel-requirement)  | requirement  | RequirementPackage  | RequirementFactory  |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Interaction](https://github.com/eclipse/capella/wiki/Metamodel-interaction)  | interaction  | InteractionPackage  | InteractionFactory  |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Information](https://github.com/eclipse/capella/wiki/Metamodel-information)  | information  | InformationPackage  | InformationFactory  |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Communication](https://github.com/eclipse/capella/wiki/Metamodel-communication)  | communication  | CommunicationPackage  | CommunicationFactory  |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Data Type](https://github.com/eclipse/capella/wiki/Metamodel-datatype)  | datatype  | DatatypePackage  | DatatypeFactory  |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Data Value](https://github.com/eclipse/capella/wiki/Metamodel-datavalue)  | datavalue  | DatavaluePackage  | DatavalueFactory  |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Modelling Core](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore)  | modellingcore  | ModellingcorePackage  | ModellingcoreFactory  |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Behavior](https://github.com/eclipse/capella/wiki/Metamodel-behavior)  | behavior  | BehaviorPackage  | BehaviorFactory  |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Activity](https://github.com/eclipse/capella/wiki/Metamodel-activity)  | activity  | ActivityPackage  | ActivityFactory  |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Replicable Elements](https://github.com/eclipse/capella/wiki/Metamodel-re)  | Re  | RePackage  | ReFactory  |
![](https://raw.githubusercontent.com/eclipse-platform/eclipse.platform.images/master/org.eclipse.images/eclipse-png/org.eclipse.pde.runtime/icons/obj16/package_obj.png) [Libraries](https://github.com/eclipse/capella/wiki/Metamodel-libraries)  | libraries  | LibrariesPackage  | LibrariesFactory  |

Additional information can be found here : [dsd-dbs.github.io/how-to-explore-capella-mm](https://dsd-dbs.github.io/py-capellambse/development/how-to-explore-capella-mm.html)

Metamodel are defined in ecore files located under plugins ending by *.gen
## Model Analysis

[Model Analysis documentation](https://github.com/eclipse/capella/blob/master/doc/plugins/org.polarsys.capella.ui.doc/html/12.%20Model%20Analysis/12.5.2%20Acceleo%202%20Queries.mediawiki#advanced-queries)

> One easiest way to retrieve references or attributes is to open the Properties View and go the Expert tab then choose relevant references/attributes for your query 
> 
> ![](https://raw.githubusercontent.com/eclipse/capella/master/doc/plugins/org.polarsys.capella.ui.doc/html/12.%20Model%20Analysis/Images/12_5_%20Acceleo%20Queries_html_m44230212.png)
> 
> You just have to write the reference name in a camelCaseFormat to use it with Aql (e.g. Available In States => availableInStates) or in some case with the corresponding getter function getAvailableInStates