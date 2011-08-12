#Getting started as a JCrypTool Developer

This page is intended for new JCrypTool developers who need to set up their development environment and their workspace for the first time. In order to get you started as easy and fast as possible, please follow these instructions carefully.

Keep in mind that JCrypTool actually consists of two Git repositories: The **Core repository** takes care of the JCrypTool runtime, editors, basic views, etc. The plug-ins provided in this repository are required. The **Crypto repository** contains different crypto plug-ins for the JCrypTool platform. All plug-ins provided there are not required to run the JCrypTool platform, but they do provide useful samples you can use for your crypto plug-in development.
##Prerequisites
In order to develop for **JCrypTool Core** and/ or **JCrypTool Crypto** you need

* A [Java SE Runtime Environment (JRE) or Java SE Development Kit (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index.html) version 1.6 or newer.
* [Eclipse Indigo](http://www.eclipse.org) - download the **Eclipse Classic** or **Eclipse for RCP and RAP Developers** package (other packages are not suitable for plug-in development without downloading additional plug-ins) in version 3.7.x.
* Use the Eclipse update manager to install EGit/JGit via the Indigo update site as Git plug-in. 

No other plug-ins are required, but there are a couple of other useful plug-ins which we do [recommend](doc-PlugIns).

**Important:** You can use a newer Java version as 1.6, but all JCrypTool Core plug-ins have to be Java 1.6 compatible (set JavaSE-1.6 as Execution-Environment in the plug-in manifest as shown below). Plug-ins that require Java 1.7 or higher will not be shipped with the core release but will be available through our update site. So we recommend using Java 1.6 and to set Java 1.6 as minimum execution environment for your plug-in as shown below.

![Execution Environment](images/manifest_execution_environment.png)
##Obtaining the JCrypTool sources
As JCrypTool actually consists of two projects, we do have two different repositories as well: JCrypTool Core and JCrypTool Crypto. Both offer anonymous read access. When setting up Eclipse for JCrypTool development for the first time, start your Eclipse IDE with a new (empty) workspace. 

In case of any GitHub trouble have a look at the [GitHub help pages](http://help.github.com/).
###Creating a GitHub user
In case you want to use a named user with or without write access you need to create one on [GitHub](https://github.com). And you need to provide a public key for this user.

To create one, open the Eclipse preferences and switch to the **General - Network Connections - SSH2** page. Click the **Generate RSA Key...** button on the second tab. Feel free to enter any optional comment, but you must provide a passphrase! Do not use blanks in your passphrase. After that click on **Save Private Key...** and store the keys in the given directory. Copy the public key from the large text box and add it to your user on your [GitHub account page](http://help.github.com/mac-set-up-git/).

![Creating a SSH2 key](images/git_create_key.png)
###Preparing your Git environment
Open the Eclipse preferences again and switch to the **Team - Git - Configuration** page. Stay on the first tab **User setting**. Create two new entries with the **New Entry...** button on the bottom. The first entry should be **user.name** as key with your real name (first and lastname), the second key **user.email** with the email address you used when creating your GitHub user.

![Preparing the Git environment](images/git_config_environment.png)

###Checking out the sources
In order to start your development, you need to check out the JCrypTool sources from the Git repositories. All JCrypTool Core projects are required. Those projects contain the JCrypTool platform as well as some basic plug-ins required by the JCrypTool platform. All JCrypTool Crypto projects in the second repository are optional. Those projects contain the crypto plug-ins. We strongly recommend checking out both repositories and all contained projects.

To check out all JCrypTool projects you have to create new repository locations for both repository URLs in the **Git Repository Exploring** perspective. Switch to this perspective and add the two URLs with the help of the **Clone a Git repository and add the clone to this view** wizard in the **Git Repositories** view.

The first page of the wizard requires only the URI of the Git repository:

* Core: git@github.com:jcryptool/core.git
* Crypto: git@github.com:jcryptool/crypto.git

Simply copy and past one of the URIs into the URI textfield, all the other fields are extracted automatically from this information. Do not change any of the values automatically generated, even keep the User git! The only thing you have to do is to deselect the **Store in Secure Store** checkbox on the bottom of the page. Do not provide any password here and click on **Next** to continue to the next page.

![Clone Git Repository (1)](images/git_clone_wizard_1.png)

Now a dialog will pop up, asking for your GitHub password. This is the passphrase you provided for your SSH2 key, **not** your GitHub password. Simply enter it. The branches textfield will be updated with our branch information. Keep the selections and click on **Next** to continue.

![Clone Git Repository (2)](images/git_clone_wizard_2.png)

The third page asks for the directory to store the Git repository on your computer. You can keep the suggested default or change it. Do not use your current Eclipse workspace as Git repository, always store it in a different directory. Keep the other information and click on **Finish**.

![Clone Git Repository (3)](images/git_clone_wizard_3.png)

This updates the **Git Repositories** view with the repository just added. Simply right click on the created entry and select **Import Projects...**.

![Importing projects (1)](images/git_import_projects_1.png)

Keep all information on the first wizard page and click on **Next** to continue.

![Importing projects (2)](images/git_import_projects_2.png)

The second page lists all discovered projects. Since we need all of them click on **Finish** to start the import process.

![Importing projects (3)](images/git_import_projects_3.png)

That's it, all projects are now available in your local workspace. In case you are interested in both JCrypTool repositories you need to clone the other repository as well; simply repeat all the steps discribed in the **Checking out the sources** section above.

When you are done you should check your workspace: a yellow exclamation mark in a feature project (these projects normally end with **.feature**) indicates that one or more (required) plug-ins are missing. In this case open the feature in the **Feature Manifest Editor**, switch to the **Plug-ins** tab and make sure that all listed JCrypTool plug-ins are available in your workspace. 

**At this point ignore any warning in the feature projects org.jcryptool.core.dependencies.feature and org.jcryptool.core.dependencies.nl_de.feature. We will fix that later.**
