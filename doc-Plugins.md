#Recommended plug-ins for JCrypTool development

This list contains some recommendations for plug-ins we are using to develop JCrypTool. All those plug-ins are optional, feel free to use others.

##Code Checker
[Checkstyle](http://eclipse-cs.sourceforge.net) checks your code for configurable violations. You should use our [Checkstyle](Checkstyle.xml) configuration (right click and save to your disk).

[FindBugs](http://findbugs.sourceforge.net/) scans your code for bugs and various other problems. We recommend scanning your code before pushing it to our repository.

##GUI Editor
[WindowBuilder](http://www.eclipse.org/windowbuilder) is the recommended visual GUI builder for JCrypTool plug-ins. Can be installed via the Indigo Update Site.

##Testing
We are using JUnit tests to test the JCrypTool Core and certain JCrypTool Crypto plug-ins. [EclEmma](http://www.eclemma.org) is the perfect tool to verify that your tests cover all available code.

Use [FindBugs](http://findbugs.sourceforge.net) to scan your code for various bugs and problems.

##UML
Generally we do not use UML diagrams but you are of course welcome to design and use diagrams. Our recommended plug-in is [Papyrus UML](http://www.eclipse.org/modeling/mdt/papyrus).

##Build
[EclipseNSIS](http://eclipsensis.sourceforge.net/) is used to create the exe-installers for Windows. This plug-in works on Windows operating systems only.