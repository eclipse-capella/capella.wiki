[Changelog](https://github.com/eclipse/capella/compare/v1.4.1...v1.4.x) - [Pending reviews](https://github.com/eclipse/capella/pulls?q=is%3Apr++is%3Aopen+base%3Av1.4.x) - [Currently planned issues](https://bugs.eclipse.org/bugs/buglist.cgi?list_id=19826517&product=Capella&query_format=advanced&target_milestone=1.4.2)

## Summary
- Richtext edition improvements
- Performance improvements
- REC/RPL fixes
- Transitions fixes

## Richtext edition improvements
### Introduction of new toolbar buttons to avoid data lost in description editor
The Refresh button has been added in case of problems of editor loading (e.g. images are not loaded).
[[images/1.4.2/RefreshButton.png]]

### Improve the synchronization between the description editor and element selection
Previously, switching quickly between elements with an opened description editor in property view, the description of an element can be unexpectedly replaced by the description of another element. With this version, we make sure that this use case is properly handled.

## REC/RPL fixes
Some bugs related to the instanciation of RPL from library have been fixed

## Transition fixes
Some bugs related to the transition of allocated functions, the scenario initialization, etc. have been fixed
