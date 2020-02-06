## In a standard Eclipse Plugin Development platform

- If you intend to contribute to Capella core code (for addons developements, you shall use a Capella Studio), one way is to use an standard Eclipse and run Capella as a Target Platform.

`Windows > Preferences > Plugin Development > Target Platform` and set the capella folder of a Capella installation.

When running as Normal/Debug, you just have to choose `org.polarsys.capella.rcp.product` as `Product to Run`

`Run > Run Configurations > Double Click on Eclipse Application to create a new Running Platform > Program to Run > org.polarsys.capella.rcp.product`

## Capella Studio

A development environment can also be configured manually by Installing a Capella Studio and install GIT adapter in it.

* First, download and run Capella Studio ;
* After launch, open Help then Install new software... wizard ; 
* Type in EGit update site URL in Work with field and press ENTER ;
* Tick Eclipse Git Team Provider then Next twice and Finish. 
* Open Windows then Open Perspective and select Other.. Git ;

## Automated Setup

Another way to setup a capella development environment is by using the eclipse installer. See the [Oomph Setup](https://wiki.eclipse.org/Capella/Oomph_Setup) page for more info.
* Wait and Accept when asked for restart
