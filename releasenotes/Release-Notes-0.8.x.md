# Capella 0.8.3
* Improved odesign for class diagram
* Integration of Diff Merge pattern 0.4.2
* Fixed missing Property type name for Association creation tool
* Cleared remaining references to the holding Resource in the model on refinement trigger
* Fixed cancel action when using "Pencil" tool
* Enhancement of Go To action for Instance Role to propose both part and type
* Fixed delegation of communications links in the refined scenario
* Fixed error on deletion of 2 ports on 2 different functions 
* Fixed links in the target component on update of Communication Links 
* Fixed missing Constant name for Drag and Drop tools in Mode and States Diagram
* Fixed Contextual menu issues on Semantic Browser

# Capella 0.8.4
* 675 - [LAB] Show/Hide component containing a function with category does not work
* 689 - Enhance Semantic Editing Domain extension possibilities
* 695 - Addition of review attribute in Progress Monitoring Overview
* 702 - Update splashscreens and version for future patch 0.8.4/1.0.1
* 706 - Add an element filter for Set Progress Monitoring
* 707 - Some Navigation QF are no more available due to fix #216
* 724 - NullPointerException&nbsp;: The constraint 
"org.polarsys.capella.core.data.interaction.validation.DWF_DS_21" is 
disabled. It will not be evaluated.
* 748 - Can't delete a link from constraint to PComponent in [PAB]
* 750 - [LAB] Allocation Management tool shall propose to allocate functions to child Logical component
* 752 - Remove 2 deprecated business queries PhysicalComp_ImplementedLCS and PhysicalNode_ImplementedLCS
* 753 - Remove references to metaclasses implementation
* 754 - Diagram tool tests are not run in Capella test suite job
* 755 - [SAB] Switch category tool does not work on category between 2 parent system functions
* 757 - Replace Acceleo expression by Java service for Hide Allocated Interactions filter
* 761 - Copyright is invalid

# Capella 0.8.6

Changes below include change done for Capella 0.8.5 (not officially delivered version).

* 798 - Update Capella version to 0.8.5
* 811 - Merge Test Suite job in Zip job
* 839 - Stack overflow on functional transition
* 856 - Drag-n-drop a component into a xAB impossible
* 868 - REC / RPL selection for update 
* 873 - Semantic Browser / State Machine
* 876 - [DIAGRAM] In LAB, DnD of a LF from a LC to a LA changes color to black
* 877 - Modify Capella attachment handler to avoid possible elements that are not contained in a resource
* 884 - Refinement does not work with CDOResource in v0.8.x

# Capella 0.8.7
* 900 - ConcurrentModificationException occurs randomly during auto tests execution
* 1006 - Capella freezes when there is cycle with deployment links
* 1247 - Add Diagram fix in order to migrate old diagrams annotations
* 1299 - Reduce calls of EObject.eResource() in Capella
* 1302 - Reduce calls of getDiagramElementMapping() in Capella
* 1303 - Improve Get Mapping By Name accesses
* 1306 - Show/Hide of Function involving FE with Exchange Categories can lead to useless Edge creation
* 1308 - Add the option to only clean DAnnotations instead of migrate them
* 1309 - [PERFORMANCE]Switch Categories&nbsp;: Improve related exchanges computation
* 1310 - [Performance] Enhancement of Select All and Cut actions on diagram 
