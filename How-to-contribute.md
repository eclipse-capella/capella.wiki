# Introduction

## Issues tracker
Capella uses Bugzilla to track ongoing development and issues.

* Search for issues: https://bugs.eclipse.org/bugs/buglist.cgi?product=Capella
* Create a new report: https://bugs.eclipse.org/bugs/enter_bug.cgi?product=Capella

Be sure to search for existing bugs before you create new ones. 

## Legal stuff
Apologies in advance for the extra work required here. This is necessary to comply with the Eclipse Foundation's
strict IP policy.

In order for any contributions to be accepted you MUST do the following things.
* Sign the [Eclipse Contributor Agreement](https://www.eclipse.org/legal/ECA.php).
To sign the Eclipse ECA you need to:
  * Create an eclipse account if you don't already have one. Anyone who currently uses Eclipse Bugzilla or Gerrit systems already has one of those.
If you don’t, you need to [register](https://accounts.eclipse.org/user/register).
  * [Login to sign ECA](https://accounts.eclipse.org/user/login?destination=user/eca), select the “Contributor License Agreement” tab.
* Add your github username in your Eclipse Foundation account settings. Log in it to Eclipse and go to account settings.
* "Sign-off" your commits

Every commit you make in your patch or pull request MUST be "signed off".
For more details, you can read the [eclipse contribution guide](https://wiki.eclipse.org/Development_Resources/Contributing_via_Git).

## Contact
Contact the project developers via the project's "dev" list.
* https://eclipse.org/mailman/listinfo/capella-dev

# How to contribute code

## How to configure the repository

First of all you must fork and clone the capella repository. Once the clone is over, you should have something similar to this:
<img src="https://user-images.githubusercontent.com/59692543/75347746-bea9cf00-58a1-11ea-9fad-3d16af18539d.png" width="300"/>

In order to keep your repository synchronized with the original eclipse repository you must add a new remote, in this example we call it **eclipse**, but the name is up to you. If you do decide to use another name, please update the **fetch** and **push** data accordingly:

<img src="https://user-images.githubusercontent.com/59692543/75349438-11d15100-58a5-11ea-9015-24d3aaed65b9.png" width="300"/>

Pointing to https://github.com/eclipse/capella.git 

<img src="https://user-images.githubusercontent.com/59692543/75350325-98d2f900-58a6-11ea-9bed-333ff45ef4ea.png" width=350/>

Once this is done, we must configure the fetch for this remote, you can only add the main branches like so:
* refs/heads/master:refs/remotes/eclipse/master
* refs/heads/v*:refs/remotes/eclipse/v*

<img src="https://user-images.githubusercontent.com/59692543/75349666-85735e00-58a5-11ea-9171-61112b01bddb.png" width=350/>

And the push:
* refs/heads/master:refs/heads/master
* refs/heads/v*:refs/heads/v*

<img src="https://user-images.githubusercontent.com/59692543/75349934-e733c800-58a5-11ea-9e0c-b87bfba2b424.png" width=350/>

Once this is done, you should have something like this:

<img src="https://user-images.githubusercontent.com/59692543/75351068-cd938000-58a7-11ea-94c1-8475c654efff.png" width=500/>

In order to synchronize your fork just rebase your own branches on the latest eclipse branches.

## Capella Code Guidelines

### Code Formatting
If you contribute to Capella core, you have to import `capella.epf` preferences to use proper text formatting.
(`File > Import > General > Preferences` and choose the `capella.epf` at the root of Capella Git repository with all options checked)

### License headers
Before submitting a patch, make sure that newly added source files have a proper license header. 
The license header must be applied to `.java`, `.xml`, `.properties` files.

You can refer to any existing file to see Copyright header format.

### Documentation
Please make sure that documentation is updated accordingly to new added features and changed interfaces.

### Automated tests
Before submitting a patch, make sure that new added features and fixed issues are covered by automated tests.
Tests are defined in tests/ git repository.
