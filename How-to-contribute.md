
## Issues tracker
Capella uses Github to track ongoing development and issues. 
* [Repositories](https://github.com/eclipse/capella/wiki/Repositories)

Be sure to search for existing bugs before you create new ones. 

## Legal stuff
Apologies in advance for the extra work required here. This is necessary to comply with the Eclipse Foundation's
IP policy.

In order for any contributions to be accepted you MUST do the following things.
* Sign the [Eclipse Contributor Agreement](https://www.eclipse.org/legal/ECA.php).
To sign the Eclipse ECA you need to:
  * Create an Eclipse Account **with the same mail than your GitHub account**, if you don't already have one. Anyone who currently uses Eclipse Bugzilla or Gerrit systems already has one of those.
If you don’t, you need to [register](https://accounts.eclipse.org/user/register).
  * [Login to sign ECA](https://accounts.eclipse.org/user/login?destination=user/eca), select the “Contributor License Agreement” tab.
* Add your github username in your Eclipse Foundation account settings. Log in it to Eclipse and go to account settings.
* "Sign-off" your commits. Mail used in your commit shall be the same than your Eclipse Account and your GitHub account

Every commit you make in your patch or pull request MUST be "signed off".
For more details, you can read the [eclipse contribution guide](https://wiki.eclipse.org/Development_Resources/Contributing_via_Git).

**In Github Settings:**
* Email : Uncheck `Keep my email addresses private` as Github will replace sometimes your Author email with an "users.noreply.github.com" one, which are not compliant with Signed-off.

## Contact
Use [Mattermost Live Chat](https://mattermost.eclipse.org/eclipse/channels/capella-dev) to contact developpers

## Development Environment (IDE)

https://github.com/eclipse/capella/wiki/Development-Environment 

## How to configure the repository
First of all you must fork and clone the capella repository. Once the clone is over, you should have something similar to this:

<img src="https://user-images.githubusercontent.com/59692543/75347746-bea9cf00-58a1-11ea-9fad-3d16af18539d.png" width="300"/>

**That's it, you can contribute. You can directly go to the [next section](https://github.com/eclipse/capella/wiki/How-to-contribute#how-to-contribute-code)**...

But in order to keep your repository synchronized with the original eclipse repository you can add a new remote, in this example we call it **eclipse**, but the name is up to you. If you do decide to use another name, please update the **fetch** data accordingly:

<img src="https://user-images.githubusercontent.com/59692543/75349438-11d15100-58a5-11ea-9015-24d3aaed65b9.png" width="300"/>

Pointing to https://github.com/eclipse/capella.git 

<img src="https://user-images.githubusercontent.com/59692543/75350325-98d2f900-58a6-11ea-9bed-333ff45ef4ea.png" width=350/>

Once this is done, we must configure the fetch for this remote, you can only add the main branches like so:
* refs/heads/master:refs/remotes/eclipse/master
* refs/heads/v*:refs/remotes/eclipse/v*

<img src="https://user-images.githubusercontent.com/59692543/75349666-85735e00-58a5-11ea-9171-61112b01bddb.png" width=350/>

Once this is done, you should have something like this:

<img src="https://user-images.githubusercontent.com/59692543/75351068-cd938000-58a7-11ea-94c1-8475c654efff.png" width=500/>

In order to synchronize your fork just rebase your **fork** branches on the latest **main** branches.

## How to contribute code

- Just import a plugin from Capella GIT repository.

- If it doesn't compile, [Set Capella as Target platform](https://github.com/eclipse/capella/wiki/Development-Environment#in-a-standard-eclipse-plugin-development-platform).

- If it compile, then you can start to write code and run [Capella as Debug](https://github.com/eclipse/capella/wiki/Development-Environment#in-a-standard-eclipse-plugin-development-platform).

## Code

See [Development Guidelines](https://github.com/eclipse/capella/wiki/Review-rules)

You have to import `capella.epf` preferences to use proper text formatting.
(`File > Import > General > Preferences` and choose the `capella.epf` at the root of Capella Git repository with all options checked)

## License headers
Make sure that newly added source files have a proper license header. (on all `.java`, `.xml`, `.properties` files )
You can refer to any existing file to see Copyright header format.

## Documentation
Please make sure that documentation is updated accordingly to new added features and changed interfaces.

## Automated tests
Before submitting a patch, make sure that new added features and fixed issues are covered by automated tests.
Tests are defined in tests/ git repository.

## Pull requests

### Branch name format
To ease analysis of the pull request, the following format may be used for your branch name: 
`bugId-branch-small-description-of-your-bug`

<img src="https://user-images.githubusercontent.com/59692543/75352984-ea7d8280-58aa-11ea-9f24-a190babc31d1.png" width=500/>

Example: 
* 2235-master-remove-delete-button-precondition
* 8969-1.4.x-fix-system-function-copy-paste
* releng-1.3.x-update-target-platform

### Commit title and Pull Request title format
The following format must be used: 
`#issueid Small description of your bug`

Here are some valid description examples:
* #12 **Add** JUnits for diagram creation
* #15 **Remove** delete button precondition
* #16 **Fix** create component tool
* #13 **Update** target platform

### Request a review
Use 'draft' button if the pull request is not yet ready.
When your code is finished, you can add label `review-requested` on your Pull Request when you are sure you want a review

### Multiple commits policy
A pull request (PR) can contain multiple commits as long as they are all related to the same bugfix or feature. The first commit may contain the bugfix, and the second commit may contain the associated unit test.
For commits related to different bugfixes or features, multiple PRs must be opened!

If your PR contains multiple commits but it makes more sense to have a single commit (imagine you forgot to modify a file, or you iterated on the same files multiple times), then you can either squash locally and force push, or ask your reviewer to squash your commits (commits merged all in once) or not before merging by adding and `to: squash` or `to: rebase-and-merge`.

## Cherry picks
Cherry picks should **always** be done in a ascending branch order. For example **v1.3.x** > **v1.4.x** > **master**.

## How to build locally
Please refer to [Jenkins job](https://ci.eclipse.org/capella)

## Development Tutorials
https://github.com/eclipse/capella/wiki/Tutorials
