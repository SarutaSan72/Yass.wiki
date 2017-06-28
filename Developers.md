# Setup

## Requirements
Before building the project, please install:
- IntelliJ IDEA Community Edition ([https://www.jetbrains.com](https://www.jetbrains.com))
- Git ([https://git-scm.com](https://git-scm.com/))
- Launch4J (to create exe) (http://launch4j.sourceforge.net)
- NSIS (to create installer) (http://nsis.sourceforge.net)

## Setup
Change these IntelliJ IDEA settings:
- Path to Git executable

## Getting the Code
- In IntelliJ IDEA, choose `Checkout from Version Control -> GitHub`
- Project web URL is `https://github.com/SarutaSan72/Yass.git`

After checking out the project, build the Yass module (src folder). Classes will be compiled to the bin folder. Then you can start the ant tasks jar/exe/installer to create the release files (in the release folder). These two folders (bin and release) should not be committed to the repository; mark them ignored for Git.

Good entry points for coding are
- YassMain.java
- YassActions.java
- YassProperties.java
- YassSheet.java
- YassTable.java

* Run it; at the Welcome dialog, choose `Check out from Version Control -> GitHub`
* Enter the master password I told you

* Download Yass-master.zip from the project page
* Unzip Yass-master.zip to e.g. C:\Yass-master
