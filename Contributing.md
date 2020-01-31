Capella is a comprehensive, extensible and field-proven MBSE tool to
successfully design system, software, and hardware architecture. Relying on
Arcadia, a model-based methodology that covers each engineering phase, Capella
helps systems architects to formalize specification and master architectural
design

* https://www.eclipse.org/projects/polarsys.capella

## Developer resources

The project maintains the following source code repositories

* https://github.com/eclipse/capella
* https://github.com/eclipse/capella-basic-vp
* https://github.com/eclipse/capella-filtering
* https://github.com/eclipse/capella-requirements-vp
* https://github.com/eclipse/capella-sss-transition
* https://github.com/eclipse/capella-studio
* https://github.com/eclipse/capella-tools
* https://github.com/eclipse/capella-xhtml-docgen


This project uses Bugzilla to track ongoing development and issues.

* Search for issues: https://bugs.eclipse.org/bugs/buglist.cgi?product=Capella
* Create a new report: https://bugs.eclipse.org/bugs/enter_bug.cgi?product=Capella

Be sure to search for existing bugs before you create another one. Remember that
contributions are always welcome!

## Eclipse Contributor Agreement

Before your contribution can be accepted by the project team contributors must
electronically sign the Eclipse Contributor Agreement (ECA).

* http://www.eclipse.org/legal/ECA.php

Commits that are provided by non-committers must have a Signed-off-by field in
the footer indicating that the author is aware of the terms by which the
contribution has been provided to the project. The non-committer must
additionally have an Eclipse Foundation account and must have a signed Eclipse
Contributor Agreement (ECA) on file.

For more information, please see the Eclipse Committer Handbook:
https://www.eclipse.org/projects/handbook/#resources-commit

## Contact

Contact the project developers via the project's "dev" list.

* https://eclipse.org/mailman/listinfo/capella-dev


## Capella code requirements

### Code Formatting
If you contribute to Capella core, you have to import `capella.epf` preferences to use proper text formatting.
(`File > Import > General > Preferences` and choose the `capella.epf` at the root of Capella Git repository with all options checked)

### License headers for new source files
Before submitting a patch, make sure that newly added source files have a proper license header. 
The license header must be applied to `.java`, `.xml`, `.properties` files.

You can refer to any existing file to see Copyright header format.

### Update documentation
Please make sure that documentation is updated accordingly to new added features and changed interfaces.

### Add/Update Automated tests
Before submitting a patch, make sure that new added features and fixed issues are covered by automated tests.
Tests are defined in tests/ git repository.
