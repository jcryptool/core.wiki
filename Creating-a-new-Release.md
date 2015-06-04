The required steps described below depend on what you intend to release. The typical case is that you want to release your new (crypto) plug-in and test it outside the Eclipse IDE directly in the JCrypTool platform. This is described in **[Releasing your (crypto) plug-in](Creating-a-new-Release#releasing-your-crypto-plug-in)**.

In case you want to create a complete JCrypTool release you need to follow the instructions given at **[Executing the automatic zip/tar.gz file release (Eclipse Tycho Build)](Creating-a-new-Release#executing-the-automatic-ziptargz-file-release-eclipse-tycho-build)** (preferred) or **[Executing the manual zip file release (Eclipse PDE Build)](Creating-a-new-Release#executing-the-manual-zip-file-release-eclipse-pde-build)**.

# Releasing your (crypto) plug-in

A JCrypTool plug-in must be exported as any other Eclipse plug-in. Open your plugin.xml in the Plug-in Manifest Editor and switch to the Overview page. Locate the **Export Wizard** link in the **Exporting** section:

![Eclipse Export Wizard](images/exporting.jpg)

Click on it and select a directory to export to. Make sure the **Package plug-ins as individual JAR archives** checkbox is selected on the **Options** tab.

![Eclipse Export Wizard](images/export_wizard.jpg)

Click **Finish**. The directory specified before should now contain your plug-in as a single jar file. Simply copy this jar file into the **dropins** folder of your JCrypTool installation and (re-)start JCrypTool. Your plug-in should now be available in JCrypTool.

In case your plug-in is separated across more than one plug-in projects you will find more than one jar file into the directory. Copy all those files into the dropins folder.

# Executing the automatic zip/tar.gz file release (Eclipse Tycho Build)

The preferred way of building a JCrypTool release is to use the Eclipse Tycho based build (requires [Apache Maven](http://maven.apache.org) version 3.x). The build process may take several minutes but is fully automated.

The main pom file (the JCrypTool parent pom) to generate a release for all supported platforms is located in the **org.jcryptool.releng** project. This file (pom.xml) generates the artifacts for all platforms using Maven. Using this variant automatically updates the release date in each plug-in property file and the JCrypTool about dialog. This pom file therefore contains a timestamp element which not only formats the timestamp but sets the build type as well (*weekly*, *release candidate* or *final*).

## Initial Configuration

Before starting the first build you need to configure Maven once by increasing the heap size. 

### Windows
Open the **mvn.bat** file in MAVEN_HOME/bin and add the following line

    set MAVEN_OPTS="-Xmx512m"

### Linux/ OS X
Open the **mvn.sh** file in MAVEN_HOME/bin and add the following line

    export MAVEN_OPTS="-Xmx512m"

## Starting the build
Open the **org.jcryptool.releng** directory in a terminal. There are three different types of releases available:

Enter and execute the following line to build a stable release for all supported platforms:

    mvn clean package

Enter and execute the following line to build a weekly build for all supported platforms (a weekly build contains the *weekly* in the release id in the about dialog):

    mvn clean package -Dbuild=weekly

Enter and execute the following line to build and sign all generated artifacts with the JCrypTool key (this key is not available in the GitHub repository):

    mvn clean package -Djcryptool.keystore=[path to jks file] -Djcryptool.alias=[key alias] -Djcryptool.storepass=[store password] -Djcryptool.keypass=[key password]

Signed or not, all generated artifacts will be stored in the **core/org.jcryptool.product/target/products** directory. These files are ready to ship. The categorized and therefore ready to ship p2 repository (a.k.a. p2 update site) is generated in **org.jcryptool.repository/target/repository**.

# Executing the manual zip file release (Eclipse PDE Build)

This is the simple alternative in case you don't want to use the Maven Tycho build or want to generate the release for one platform only. The zip file(s) must be generated with the export wizard called via the **jcryptool.product** file. Simply open this file and click on the **Eclipse Product export wizard** link. 

![Eclipse Product export wizard page 1](images/export_wizard_1.jpg)

Deselect the **Export for multiple platforms** checkbox in case you only want to generate a release for your platform. Otherwise click the **Next** button and select the platforms you require.

![Eclipse Product export wizard page 2](images/export_wizard_2.jpg)

Required platforms for a complete JCrypTool release are Linux (*gtk/x86*, *gtk/x86_64*), Mac OS X (*cocoa/x86*, *cocoa/x86_64*) and Windows (*win32/x86*, *win32/x86_64*).

## Categorizing the update site
This step is only required if you intend to publish the update site created before. You do not need the update site in case you only want to test your plug-in in the JCrypTool runtime. 

The update site (the created repository folder) requires categorization when created with the manual process (the automatic release does that automatically). Copy the whole repository folder to **org.jcryptool.repository/target/repository** and launch the **Update Site Categorization.launch** file in the **org.jcryptool.repository** project (in Eclipse). This categorizes the update site and updates two files in the repository project. Simply upload the folders' contents to our webspace.

# Creating executable installers for Windows

This part does not replace the zip-file generation described before. Instead, the two exe installers for Windows must be generated in a separate step (both for automatic and manual build), which requires the [Nullsoft Scriptable Install System (NSIS)](http://sourceforge.net/projects/nsis) as well as the [Eclipse NSIS plug-in](http://eclipsensis.sourceforge.net) on Windows (other operating systems are not supported). This plug-in is incompatible with Eclipse 4 and newer, you have to use Eclipse 3.7 (Indigo).

The configuration files **setup-32.nsi** and **setup-64.nsi** contain several version information properties, which must be updated before executing the script.

1. Start with the x86 Windows zip file created before (automatic or manual build) and extract this file into the **org.jcryptool.releng** project. This creates a **jcryptool** folder in this project.
2. Run the **setup-32.nsi** file (**Run As - NSIS Script**).
3. Move the generated exe file to a different folder and delete the **jcryptool** folder in the **org.jcryptool.releng** project.
4. Now extract the x86_64 Windows zip file in **org.jcryptool.releng**.
5. Run the **setup-64.nsi** file (**Run As - NSIS Script**).
6. Move the generated exe file to the other exe file created in step 3. 

#Tagging the Repositories

Both repositories, core and crypto, must be tagged with the release name, e.g. RC5.

`git tag -a RC5 -m "Release Candidate 5 (0.9.5)"`
_(-a tag name, -m message, add e.g. 6790f72 as commit hash to tag a specific version)_

`git push --tags`

To delete a wrong tag

`git tag -d RC5` _(deletes the tag in the local repository)_

`git push origin :refs/tags/RC5` _(deletes the tag in the remote repository)_

See [GitHub Releases](https://github.com/blog/1547-release-your-software) for more information.