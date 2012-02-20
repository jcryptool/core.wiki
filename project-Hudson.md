#Project Ideas - Hudson Build Process

Set up and document the complete JCrypTool build process on Hudson using the existing Maven/ Tycho configuration. Each plug-in contains a working pom-file; however the integration into Hudson is not working so far. Output must be the executables for all supported platforms (Linux, OS X (Carbon and Cocoa) and Windows) for all architectures (32 and 64 bit, except Carbon only 32 bit) as well as a complete update site (with categories like configured in category.xml (org.jcryptool.releng)).

##Required Features
* Setup Hudson locally on your computer and bring the JCrypTool build to work
* Tycho build must work locally without Hudson (mvn execution in bash)
* Required changes to pom files
* Instructions (wiki) for Hudson setup

##Optional Features
* NSIS integration for Windows executables (setup-32.nsi and setup-64.nsi in org.jcryptool.releng)
* Plug-in signing during build
* About dialog (and some ini-files) update with current release date plus push to Git repository
* Automatic tagging in both Git repositories
* Sonar integration/ check in Hudson build process
* FindBugs integration/ check in Hudson build process
* Checkstyle integration/ check in Hudson build process (with our Checkstyle configuration)
* Automatic upload of build artifacts and update site to our portal (via SFTP)

##Out of Scope

##Required Knowledge
* Good Java and Eclipse (plug-in, RCP) developer skills
* Good Hudson knowledge
* Good Maven/ Tycho knowledge
* English