## Release Plan

> All fixed issues can be retrieved here : [Fixed issues](https://github.com/eclipse/capella/milestone/34?closed=1)

## Improved documentation

![image](https://user-images.githubusercontent.com/34767327/144580319-ba6e5fe1-f2c4-49ea-afa8-e3b660b606dc.png)
![image](https://user-images.githubusercontent.com/34767327/144580199-34e0f076-6d97-43a8-b320-38d6954c4418.png)
![image](https://user-images.githubusercontent.com/34767327/144580190-2605ca79-7c3a-4eba-aa94-4d1871d32963.png)

## Online documentation for Kitalpha and Diffmerge

Kitalpha, Diffmerge, Amalgam and EGF source code have been migrated to Github. (all those are inner components of Capella)

With this migration, we now benefit of an online version of the embedded documentation.

- [Kitalpha](https://github.com/eclipse/kitalpha/wiki)
- [Diffmerge](https://github.com/eclipse/org.eclipse.emf.diffmerge.core/wiki)

## Provide z-order menus/shortcuts("Ctrl+F", "Ctrl+Shift+F") on edges to handle jump links (e.g tunnels)

The user can change the z-order on edges with the following actions:

* Launch action "Format/Order/Send to Back" (through the corresponding contextual menu)
* Shortcut keys "Ctrl+Shift+F" (select fe1 and fe3 => z-order is changed)

![image](https://user-images.githubusercontent.com/34767327/144580460-3896e7a0-4aae-4586-9476-5f14332e011b.png)

* Shortcut keys "Ctrl+F" (select fe2 => jump link is now drawn on fe1 instead of fe2, at the crossing between fe1 and fe2. Nothing is changed at the crossing between fe2 and fe3).

![image](https://user-images.githubusercontent.com/34767327/144580533-ef32a53a-b73d-4909-8105-2c0f51646a5c.png)


## Replace PNG images in Capella diagram by SVG ones for better zooming quality

From Capella 5.2.0, Diagram images have all been replaced by SVG to significantly improve zooming capabilities both in Capella and Capella Web Viewer.

The elements impacted by this change are:

* Capabilities, Missions, Capability Realization
* Function kinds (Fork etc...)
* Components, Actors
* Initial, final and terminate state
* Configuration items
* Delete Message
* Additionally, some elements used to have drop shadow effects such as capabilities, missions or states in order to get better edge routing and exportation.

Below, some examples:

![image](https://user-images.githubusercontent.com/34767327/144580622-dafa01e9-e69f-4bac-9bda-017aaaae2cf8.png)

Projects need to be migrated to Capella 5.2 to use SVG images.



