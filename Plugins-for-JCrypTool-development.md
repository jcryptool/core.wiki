This page contains various recommendations for plug-ins some of us are using to develop JCrypTool. [Code Quality](#code-quality) plug-ins are a must use, including the [JCrypTool Checkstyle](https://raw.githubusercontent.com/jcryptool/core/master/org.jcryptool.releng/checkstyle.xml) configuration. Other plug-ins are optional.

Use the Eclipse update manager or the [Eclipse Marketplace](http://marketplace.eclipse.org) for an easy installation wherever possible.

# Required Plug-ins

Use these plug-ins frequently. [FindBugs](#findbugs) identifies a lot of nasty bugs that will cause problems sooner or later. [Checkstyle](#checkstyle) configured to use the JCrypTool configuration makes sure all our code shares a common structure. You are required to remove the identified warnings before pushing your sources! 

**Any plug-in project in one of our official JCrypTool Git repositories is required to format its code according to our formatter configuration and to use Checkstyle to verify and rework according to our Checkstyle configuration.**

## Code Quality
### Eclipse Code Formatter
Open the Eclipse preferences and switch to the **Java - Code Style - Formatter** page. Click on **Import...** and switch to the JCrypTool **core** repository you have previously cloned. Locate the [org.jcryptool.releng](https://github.com/jcryptool/core/tree/master/org.jcryptool.releng) project in there and select the [formatter.xml](https://raw.githubusercontent.com/jcryptool/core/master/org.jcryptool.releng/formatter.xml) file. Click **Open** and after that **Apply** in the main preferences dialog:

![Configure the Eclipse code formatter to use the JCrypTool code style configuration](images/plug-ins_formatter.jpg)

### Checkstyle
[Checkstyle](http://eclipse-cs.sourceforge.net) checks your code for violations against Java and JCrypTool policies. You have to use our [checkstyle.xml](https://raw.githubusercontent.com/jcryptool/core/master/org.jcryptool.releng/checkstyle.xml) configuration available in the [org.jcryptool.releng](https://github.com/jcryptool/core/tree/master/org.jcryptool.releng) project as well.

Open the Eclipse preferences, switch to the **Checkstyle** preference page and click on **New...**. Select **External Configuration File** in the **Type** drop down and enter **JCrypTool Checkstyle** as **Name**. Click on **Browse...** and navigate to the **org.jcryptool.releng** folder in the **core** repository again. Select the **checkstyle.xml** file and click on **Open**. Highlight the new JCrypTool Checkstyle entry in the table and click on **Set as Default** and on **OK** afterwards:

![Configure Checkstyle to use the JCrypTool Checkstyle configuration](images/plug-ins_checkstyle.jpg)

Checkstyle is enabled now but does not scan your plug-in automatically. Right click on your plug-in in the **Package Explorer**, select the **Checkstyle** submenu and **Check Code with Checkstyle**. All violations will be listed in the normal Eclipse **Problems** view.

### FindBugs
[FindBugs](http://findbugs.sourceforge.net/) on demand scans your code for bugs and various other problems. Scan your code  often, at least before pushing it to our repository.

### Eclipse ResourceBundle Editor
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