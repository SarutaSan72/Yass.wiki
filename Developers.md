# Setup

## Requirements
Please install:
- Java SE Development Kit 8 (http://www.oracle.com/technetwork/java/javase/downloads)
- IntelliJ IDEA Community Edition ([https://www.jetbrains.com](https://www.jetbrains.com))
- Git ([https://git-scm.com](https://git-scm.com/))
- Launch4J (to create exe) (http://launch4j.sourceforge.net)
- NSIS (to create installer) (http://nsis.sourceforge.net)

## Setup
Open IntelliJ IDEA and change:
- `File -> Settings`: Path to git.exe
- `File -> Project Structure`: JDK home path

## Getting the Code
Check out the code from GitHub:
- Choose `VCS -> Checkout from Version Control -> GitHub`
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
