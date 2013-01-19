# Executing the automatic zip/tar.gz file release (Eclipse Tycho Build)
The main pom file (parent pom) to generate a release is located in the **org.jcryptool.releng** project. This file generates the releases for all platforms using Maven (version 3.x is required). Using this build automatically updates the release date in each property file.

Before starting the build, you need to setup Maven once by increasing the heap size. 

## Windows
Open the **mvn.bat** file in MAVEN_HOME/bin and add the following line: _set MAVEN_OPTS=-Xmx512m -XX:MaxPermSize=128m_ 

## Linux/ OS X
Open the **mvn.sh** file in MAVEN_HOME/bin and add the following line: _export MAVEN_OPTS="-Xmx512m -XX:MaxPermSize=128m"_

## Start the build
Open the **org.jcryptool.releng** directory in your command line and execute **mvn clean package** to build the release. All generated artifacts will be stored in the **core/org.jcryptool.product/target/products** directory. These files are ready to ship. The categorized p2 repository (a.k.a. p2 update site) is generated in **org.jcryptool.repository/target/repository**.

# Executing the manual zip file release (Eclipse PDE Build)
The zip files must be generated with the export wizard called via the jcryptool.product file. Required platforms are Linux (gtk/x86, gtk/x86_64), OS X (carbon/x86, cocoa/x86, cocoa/x86_64) and Windows (win32/x86, win32/x86_64).

# Creating the exe files
The two exe installers for Windows must be generated in a separate step which requires the NSIS plug-in. Start with the x86 Windows zip file created before (automatic or manual) and extract this file into the org.jcryptool.releng project. Run the **setup-32.nsi** file. Delete the jcryptool folder in org.jcryptool.releng and extract the x86_64 Windows zip file. Run the **setup-64.nsi** file.

# Categorizing the update site
The update site (the created repository folder) requires categorization after creating a manual release (the automatic release does that automatically). Copy the whole repository folder to **org.jcryptool.repository/target/repository** and launch the **Update Site Categorization.launch** file in the **org.jcryptool.repository** project. This categorizes the update site and updates two files in the repository project. Simply upload the folders contents to our webspace.

#Tagging the Repositories

Both repositories, core and crypto, must be tagged with the release name, e.g. RC5.

`git tag -a RC5 -m "Release Candidate 5 (0.9.5)"`
_(-a tag name, -m message, add e.g. 6790f72 as commit hash to tag a specific version)_

`git push --tags`

To delete a wrong tag

`git tag -d RC5` _(deletes the tag in the local repository)_

`git push origin :refs/tags/RC5` _(deletes the tag in the remote repository)_