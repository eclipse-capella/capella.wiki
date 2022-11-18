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


![ ](https://img.shields.io/badge/-NEW-green) Click onto the link belows to access to online documentation about detailled API concepts.


| Name  | Package prefix | Java ePackage | Java eFactory |
|---|---|---|---|
[Capella Modeller](https://github.com/eclipse/capella/wiki/Metamodel-capellamodeller)  | capellamodeller  | CapellamodellerPackage | CapellamodellerFactory |
[Capella Core](https://github.com/eclipse/capella/wiki/Metamodel-capellacore)  | capellacore  | CapellacorePackage  | CapellacoreFactory |
[Capella Common](https://github.com/eclipse/capella/wiki/Metamodel-capellacommon)  | capellacommon  | CapellacommonPackage  | CapellacommonFactory |
[Composite Structure](https://github.com/eclipse/capella/wiki/Metamodel-cs)  | cs  | CsPackage  | CsFactory |
[Operational Analysis](https://github.com/eclipse/capella/wiki/Metamodel-oa)  | oa  | OaPackage  | OaFactory |
[System Analysis](https://github.com/eclipse/capella/wiki/Metamodel-ctx)  | ctx  | CtxPackage  | CtxFactory |
[Logical Architecture](https://github.com/eclipse/capella/wiki/Metamodel-la)  | la  | LaPackage  | LaFactory |
[Physical Architecture](https://github.com/eclipse/capella/wiki/Metamodel-pa)  | pa  | PaPackage  | PaFactory |
[Deployment](https://github.com/eclipse/capella/wiki/Metamodel-deployment)  | deployment  | DeploymentPackage  | DeploymentFactory  |
[EPBS](https://github.com/eclipse/capella/wiki/Metamodel-epbs)  | epbs  | EpbsPackage  | EpbsFactory  |
[Functional Analysis](https://github.com/eclipse/capella/wiki/Metamodel-fa)  | fa  | FaPackage  | FaFactory  |
[Shared Model](https://github.com/eclipse/capella/wiki/Metamodel-sharedmodel)  | sharedmodel  | SharedmodelPackage  | SharedmodelFactory  |
[Requirement](https://github.com/eclipse/capella/wiki/Metamodel-requirement)  | requirement  | RequirementPackage  | RequirementFactory  |
[Interaction](https://github.com/eclipse/capella/wiki/Metamodel-interaction)  | interaction  | InteractionPackage  | InteractionFactory  |
[Information](https://github.com/eclipse/capella/wiki/Metamodel-information)  | information  | InformationPackage  | InformationFactory  |
[Communication](https://github.com/eclipse/capella/wiki/Metamodel-communication)  | communication  | CommunicationPackage  | CommunicationFactory  |
[Data Type](https://github.com/eclipse/capella/wiki/Metamodel-datatype)  | datatype  | DatatypePackage  | DatatypeFactory  |
[Data Value](https://github.com/eclipse/capella/wiki/Metamodel-datavalue)  | datavalue  | DatavaluePackage  | DatavalueFactory  |
[Modelling Core](https://github.com/eclipse/capella/wiki/Metamodel-modellingcore)  | modellingcore  | ModellingcorePackage  | ModellingcoreFactory  |
[Behavior](https://github.com/eclipse/capella/wiki/Metamodel-behavior)  | behavior  | BehaviorPackage  | BehaviorFactory  |
[Activity](https://github.com/eclipse/capella/wiki/Metamodel-activity)  | activity  | ActivityPackage  | ActivityFactory  |
[Replicable Elements](https://github.com/eclipse/capella/wiki/Metamodel-re)  | Re  | RePackage  | ReFactory  |
[Libraries](https://github.com/eclipse/capella/wiki/Metamodel-libraries)  | libraries  | LibrariesPackage  | LibrariesFactory  |

Metamodel are defined in ecore files located under plugins ending by *.gen
## Model Analysis

[Model Analysis documentation](https://github.com/eclipse/capella/blob/master/doc/plugins/org.polarsys.capella.ui.doc/html/12.%20Model%20Analysis/12.5.2%20Acceleo%202%20Queries.mediawiki#advanced-queries)

> One easiest way to retrieve references or attributes is to open the Properties View and go the Expert tab then choose relevant references/attributes for your query 
> 
> ![](https://raw.githubusercontent.com/eclipse/capella/master/doc/plugins/org.polarsys.capella.ui.doc/html/12.%20Model%20Analysis/Images/12_5_%20Acceleo%20Queries_html_m44230212.png)
> 
> You just have to write the reference name in a camelCaseFormat to use it with Aql (e.g. Available In States => availableInStates) or in some case with the corresponding getter function getAvailableInStates