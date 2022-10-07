# Format

## Commit message
Commit message shall contains Signed-Off and a reference to the issue.

```
#ISSUE Description

Signed-Off: user <mail>
```


## Copyright headers 

All files shall contains a copyright

- [*.java](https://github.com/eclipse/capella/blob/master/core/plugins/org.polarsys.capella.core.application/src/org/polarsys/capella/core/application/Activator.java#L1)
- [*.properties](https://github.com/eclipse/capella/blob/master/core/plugins/org.polarsys.capella.core.application/build.properties#L1)
- [*.xml](https://github.com/eclipse/capella/blob/master/core/plugins/org.polarsys.capella.core.application/plugin.xml#L3)


# New files

## New Image
When a new image is added, it shall have an EPL-2 license. (not being copied from anywhere on internet but be a new image or be copied/modified from an image already existing in Capella/Eclipse) 

The image path shall be referenced in a [license.txt](https://github.com/eclipse/capella/blob/master/core/plugins/org.polarsys.capella.core.data.res.editor/icons/full/obj16/license.txt) located aside
The license.txt file contains a link towards the original image (if image has been copied from somewhere)

💚 `/icons/full/obj16/CtxModelFile.gif - org.eclipse.emf.edit - org.eclipse.emf.edit/icons/full/obj16/ModelFile.gif`

## New plugin
When developer adds a new plugin, it shall contains an [about.html](https://github.com/eclipse/capella/blob/master/core/plugins/org.polarsys.capella.core.application/about.html) containing the license.

Those files shall be referenced on the [build.properties](https://github.com/eclipse/capella/blob/master/core/plugins/org.polarsys.capella.core.application/build.properties#L20) to be included in the final product.

## New feature
When developer adds a new feature, it shall contains
* [epl-2.0.html](https://github.com/eclipse/capella/blob/master/core/features/org.polarsys.capella.core.advance.feature/epl-2.0.html)
* [license.html](https://github.com/eclipse/capella/blob/master/core/features/org.polarsys.capella.core.ui.feature/license.html)
* [feature.properties](https://github.com/eclipse/capella/blob/master/core/features/org.polarsys.capella.core.ui.feature/feature.properties)
* [feature.xml](https://github.com/eclipse/capella/blob/master/core/features/org.polarsys.capella.core.ui.feature/feature.xml) refering to the features.properties values.

Those files shall be referenced on the [build.properties](https://github.com/eclipse/capella/blob/master/core/features/org.polarsys.capella.core.ui.feature/build.properties#L14-L16) to be included in the final product.


## Externalize Strings
All strings displayed to the user shall be externalized to a [Messages.java](https://github.com/eclipse/capella/blob/409a90c4a2ed6c9c355badee0d068c32ec47f195/core/plugins/org.polarsys.capella.common.ui.resources/src/org/polarsys/capella/common/ui/resources/prefs/Messages.java) class. [see example](https://github.com/eclipse/capella/blob/409a90c4a2ed6c9c355badee0d068c32ec47f195/core/plugins/org.polarsys.capella.common.ui.resources/src/org/polarsys/capella/common/ui/resources/prefs/ModelPreferencePage.java#L55)
 
⭕ `String message = "Please select a file"` 

💚 `String message = Messages.SELECT_FILE`

## Usage of interfaces
Usage of implementations doesn't work on Team for Capella

⭕ `SystemFunctionImpl sf = (SystemFunctionImpl)object;`

💚 `SystemFunction sf = (SystemFunction)object;`


## Commented code must be deleted.

Comments shall be used to explain code if necessary, not to comment code. 
Developer must not comment code but delete it.

⭕
```
//EObject element = (EObject) someWeirdCodeThatIDontUnderstand;
EObject element = (EObject) newCode;
```

💚 
`EObject element = (EObject) newCode;`

## Dead code
Developer shall delete dead code if encountered.

⭕
```
if (false) 
   doStuff
EObject element = (EObject) someWeirdCodeThatIDontUnderstand;
```

💚 
`EObject element= (EObject) newCode;`


## Code format
Developer must use the `capella.epf` file to format its code.

⭕ `EObject element=(EObject)newCode;`

💚 `EObject element = (EObject) newCode;`


