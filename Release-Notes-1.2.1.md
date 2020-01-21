# Capella 1.2.1

## Enhancements
* 2024 - Display Property values on diagrams
[[images/ReleaseNotes/1_018.png]]

* 2085 - Richtext editors for descriptions
[[images/ReleaseNotes/1_042.png]]

* 1780 - Create REC of entire project
[[images/ReleaseNotes/1_027.png]]

* 1673 - Ability to move elements into a library
[[images/ReleaseNotes/1_033.png]]

* 1801 - Ability to store RPL elements in specific packages 
[[images/ReleaseNotes/1_020.png]]

* 2041 - Ability to add multiple InstanceRoles for a single represented instance 
[[images/ReleaseNotes/1_007.png]]





## Bug fixes
* 1680 - Computed Simplified links between parent components
* 2034 - Simplify MetricAction#updateSelection(IStructuredSelection)
* 1278 - Better Capella Project Creation API 
* 1604 - Move to Java 8 as minimum BREE on org.polarsys.capella.common 
* 2020 - [M2] Add semantic annotation to InstanceRole, ConstraintDuration, StateFragment 
* 2032 - Capella labelDecorator enhancements 
* 1998 - Contribute IdHandler for DRepresentations 
* 2006 - UID must be migrated to XMI:ID 
* 2047 - Fix NPE on diagram refresh / migration 
* 2044 - Information view messages logged during a model validation 
* 1876 - Fix queries EPBS.allocatedPhysicalArchitecture and PA.allocatedLogicalArchitecture 
* 2070 - Improve the compatibility check between the current platform and a model with its viewpoints 
* 1947 - Replace deprecated scale preference by the new one 
* 2011 - Prevent 1.2.0 session opening without migration 
* 2037 - Performance issues on EObjectLabelProvider.getText 
* 1917 - Enhance creation and display of Physical Paths 
* 1918 - Transition on Components/Actors shall not transition the part if the component is already transitioned. 
* 1933 - Diagram corrupted after Refresh All Sub Representations with Sirius refreshes disabled 
* 1991 - The "Activate usage monitoring" option is not enabled by default 
* 2028 - Switching selection to element B after editing description of element A 
* 2045 - Rule DWF_D_42 raise error on some Capella model 
* 1807 - [Flexi] Set property value only once in OptionRenderer 
* 1810 - Order of RPL elements is random when creating RPL from REC 
* 1850 - Elements for new REC should not be suffixed by default 
* 1863 - Command Line (filepath) doesn't work on models having a space in the name 
* 1868 - Typo in getEClass() for Collection_NullValue query 
* 1870 - Cache results for BusinessQueriesProvider.getContribution 
* 1871 - [Move Elements] Do not allow partial move of elements connected to exchange 
* 1878 - Business Queries on Function Allocations should not remove current value(s) from available values 
* 1904 - [Move Elements] Components and Parts should always move together across projects 
* 1912 - Re-ordering of Exchange Items Does Not Work in Interface 
* 1915 - Cannot select REC catalog if first selected element is a parent of system engineering 
* 1996 - Validation Rule DWF_DS_20 on StateFragment returns a bad statement due to role assigned to lifelines 
* 1843 - isRecElement/isRplElement properties in RePropertyTester do not work as expected 
* 1845 - Rec creation wizard does not show suffixed elements when opened 
* 1911 - Nebula Richtext is not displayed in IE compatibility mode 


