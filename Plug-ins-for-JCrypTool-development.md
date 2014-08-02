This list contains some recommendations for plug-ins we are using to develop JCrypTool. Code Quality plug-ins are a must use, including the JCrypTool Checkstyle configuration. Other plug-ins are optional.

Use the Eclipse update manager or the [Eclipse Marketplace](http://marketplace.eclipse.org) for an easy installation wherever possible.

# Required Plug-ins

Execute these plug-ins frequently. FindBugs identifies a lot of nasty bugs that will cause problems sooner or later. Checkstyle configured to use the JCrypTool configuration makes sure all our code has some common structure. You are required to remove the identified warnings before pushing your sources!

## Code Quality
[Checkstyle](http://eclipse-cs.sourceforge.net) checks your code for configurable violations. You should use our [Checkstyle](https://raw.github.com/jcryptool/doc/master/Development/JCrypTool-Checkstyle.xml) configuration. Right click and save this file to your disk or clone our [doc](https://github.com/jcryptool/doc) repository.

[FindBugs](http://findbugs.sourceforge.net/) scans your code for bugs and various other problems. We recommend scanning your code before pushing it to our repository.

As JCrypTool supports English and German, you are required to provide two resource files for these languages in your plug-in. To make editing easier and less error prone, you should use [Eclipse ResourceBundle Editor](http://sourceforge.net/projects/eclipse-rbe). This way you can easily make sure, that all resource keys are fully available in both supported languages. Download the archive file and unzip it into the **dropins** folder in your Eclipse installation.

# Optional Plug-ins

## Graphical Design
[WindowBuilder](http://www.eclipse.org/windowbuilder) is the recommended visual GUI builder for JCrypTool plug-ins. Can be installed via the Indigo Update Site.

## Testing
We are using JUnit tests to test the JCrypTool Core and certain JCrypTool Crypto plug-ins. [EclEmma](http://www.eclemma.org) is the perfect tool to verify that your tests cover all available code.

## UML
Generally we do not use UML diagrams but you are of course welcome to design and use diagrams. Our recommended plug-in is [Papyrus UML](http://www.eclipse.org/modeling/mdt/papyrus).

## Build
[EclipseNSIS](http://eclipsensis.sourceforge.net/) is used to create the exe-installers for Windows. This plug-in works on Windows operating systems only.

## Eclipse 4
The installation of some [e4 Tools](http://download.eclipse.org/e4/downloads/) are recommended. Use the latest version and copy the update site location URL into your Eclipse update manager. Only install **E4 CSS Spy** and the **Eclipse e4 Tools**, others are not required.