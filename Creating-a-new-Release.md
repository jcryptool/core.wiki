# Executing the automatic zip file release (Eclipse Tycho Build)
The main pom file to generate a release is located in **parent** folder in the **org.jcryptool.repository** project (that is **org.jcryptool.repository/parent/pom.xml**). This file generates the releases for all platforms using Maven (version 3.x is required). You must use this file in the parent folder.

Before starting the build, you need to setup Maven once by increasing the heap size. 

## Windows
Open the **mvn.bat** file in MAVEN_HOME/bin and add the following line: _set MAVEN_OPTS=-Xmx512m -XX:MaxPermSize=128m_ 

## Linux/ OS X
Open the **mvn.sh** file in MAVEN_HOME/bin and add the following line: _export MAVEN_OPTS="-Xmx512m -XX:MaxPermSize=128m"_

## Start the build
Now open the **parent** directory in your command line and execute **mvn clean package** to build the release. All generated artifacts will be stored in **core/org.jcryptool.repository/target/products**.

# Executing the manual zip file release (Eclipse PDE Build)
The zip files must be generated with the export wizard called via the jcryptool.product file. Required platforms are Linux (gtk/x86, gtk/x86_64), OS X (carbon/x86, cocoa/x86, cocoa/x86_64) and Windows (win32/x86, win32/x86_64).

# Creating the exe files
The two exe installers for Windows must be generated in a separate step which requires the NSIS plug-in. Start with the x86 Windows zip file created before (automatic or manual) and extract this file into the org.jcryptool.releng project. Run the **setup-32.nsi** file. Delete the jcryptool folder in org.jcryptool.releng and extract the x86_64 Windows zip file. Run the **setup-64.nsi** file.

# Categorizing the update site
The update site (the created repository folder) requires categorization. Copy the whole repository folder into the org.jcryptool.releng project and launch the **Update Site Categorization.launch** file. This categorizes the update site and updates two files in the repository project. Simply upload the folders contents to our webspace.

#Tagging the Repositories

Both repositories, core and crypto, must be tagged with the release name, e.g. RC5.

`git tag -a RC5 -m "Release Candidate 5 (0.9.5)"`
_(-a tag name, -m message, add e.g. 6790f72 as commit hash to tag a specific version)_

`git push --tags`

To delete a wrong tag

`git tag -d RC5` _(deletes the tag in the local repository)_

`git push origin :refs/tags/RC5` _(deletes the tag in the remote repository)_