#Getting started as a JCrypTool Developer

This page is intended for new JCrypTool developers who need to set up their development environment and their workspace for the first time. In order to get you started as easy and fast as possible, please follow these instructions carefully.

Keep in mind that JCrypTool actually consists of two Git repositories: The Core repository takes care of the JCrypTool runtime, editors, basic views, etc. The plug-ins provided in this repository are required. The Crypto repository contains different crypto plug-ins for the JCrypTool platform. All plug-ins provided there are not required to run the JCrypTool platform, but they do provide useful samples you can use for your crypto plug-in development.
##Prerequisites
In order to develop for **JCrypTool Core** and/ or **JCrypTool Crypto** you need
* A Java SE Runtime Environment (JRE) or Java SE Development Kit (JDK) version 1.6 or newer.
* Eclipse Indigo - download the **Eclipse Classic** or **Eclipse for RCP and RAP Developers** package (other packages are not suitable for plug-in development without downloading additional plug-ins) in version 3.7.x.
* Use the Eclipse update manager to install EGit/JGit via the Indigo update site as Git plug-in. 

No other plug-ins are required, but there are a couple of other useful plug-ins which we do recommend.

**Important:** You can use a newer Java version as 1.6, but all JCrypTool Core plug-ins have to be Java 1.6 compatible (set JavaSE-1.6 as Execution-Environment in the plug-in manifest as shown below). Plug-ins that require Java 1.7 or higher will not be shipped with the core release but will be available through our update site. So we recommend using Java 1.6 and to set Java 1.6 as minimum execution environment for your plug-in as shown below.
![Execution Environment](../images/manifest_execution_environment.png)
