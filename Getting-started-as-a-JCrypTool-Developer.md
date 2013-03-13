This introduction is intended for new JCrypTool developers who need to set up their development environment and their workspace for the first time. In order to get you started as easy and fast as possible, please follow these instructions carefully.

Keep in mind that JCrypTool actually consists of three Git repositories: The **Core repository** takes care of the JCrypTool runtime, editors, basic views, etc. The plug-ins (projects) contained in this repository are always required. The **Crypto repository** contains different crypto plug-ins for the JCrypTool platform. All plug-ins (projects) provided here are not required to run the JCrypTool platform, but they do provide useful samples and may give you some ideas. The **Doc repository** is the third repository. This repository is not directly required for JCrypTool development. However, it does contain useful resources for your development work.

**Which repositories you do need to clone or fork depends on the kind of development you have in mind. You will need your own GitHub user in any case.**

* In case you are a **qualified member** of the JCrypTool Core or Crypto team, you need to clone both repositories. 
* In case you want to **improve an existing core or crypto plug-in** simply fork both repositories and develop against this fork. Send a pull request when you are done, we will check and integrate your changes afterwards.
* In case you are **developing a new crypto plug-in** (e.g. in a university project) you will not need nor receive write access to our repositories. Simply clone both repositories read-only and push your new plug-in to your own GitHub repository. If you want, we will integrate this project into our crypto repository when you are done.

In case of any GitHub questions or trouble with Git or GitHub have a look at the [GitHub help pages](https://help.github.com/) first and contact the [JCrypTool Developers Group](http://groups.google.com/group/jcryptool-developers) in case you do not find an answer there.

##Prerequisites
In order to develop for **JCrypTool Core** and/ or **JCrypTool Crypto** you need

* A [Java SE Runtime Environment (JRE) or Java SE Development Kit (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index.html) version 1.6 or newer.
* [Eclipse Juno](http://www.eclipse.org) - download the **Eclipse for RCP and RAP Developers** package (**Eclipse Classic** is an alternative, other packages are not suitable for plug-in development without downloading additional plug-ins) in version 4.2.x. Keep in mind that using any other Eclipse version as 3.7 requires a target platform (see below).
* The **EGit/JGit** plug-in, which you can install with the update manager via the Juno update site (it may already be contained in the downloaded Eclipse package).

Install the Java Runtime, Eclipse and, if required, the EGit plug-in. No other plug-ins are required for your JCrypTool development. However, there are a couple of other useful [[plug-ins|Recommended-plug-ins-for-JCrypTool-development]] we do recommend.

**Important:** You can use a newer Java version as 1.6, but all JCrypTool Core plug-ins have to be Java 1.6 compatible (set JavaSE-1.6 as Execution-Environment in the plug-in manifest as shown below). Plug-ins that require Java 1.7 or higher will not be shipped with the core release but will be available through our update site. So we recommend using Java 1.6 and to set Java 1.6 as minimum execution environment for your plug-in as shown below (this is done in the plugin.xml/ MANIFEST.MF file).

![Execution Environment](images/manifest_execution_environment.png)
##Setting up your workspace
JCrypTool is developed on different platforms. It is important that all platforms use a common workspace encoding: which is **UTF-8**. Since this is not the Eclipse default you need to change this right away once for your workspace. Open the Eclipse **Preferences** and look for the **Workspace** page in the **General** section. Locate the **Text file encoding** group, select **Other** and choose **UTF-8** in the drop down box. Leave the preferences (click on **OK**).

![Setting up the workspace encoding](images/setup_workspace_encoding.png)

##Obtaining the JCrypTool sources
As JCrypTool actually consists of two projects, we do have two different repositories as well: JCrypTool Core and JCrypTool Crypto. Both offer anonymous read access. When setting up Eclipse for JCrypTool development for the first time, start your Eclipse IDE with a new (empty) workspace.

###Creating a GitHub user
In case you want to use a named user with or without write access you need to create an account on [GitHub](https://github.com). And you need to provide a public key for this user.

To create a new public key, open the Eclipse preferences and switch to the **General - Network Connections - SSH2** page. Click the **Generate RSA Key...** button on the second tab. Feel free to enter any optional comment, but you must provide a passphrase! Do not use blanks in your passphrase. After that click on **Save Private Key...** and store the keys in the given directory. Copy the public key from the large text box and add it to your user on your [GitHub account page](http://help.github.com/mac-set-up-git/).

![Creating a SSH2 key](images/git_create_key.png)
###Preparing your Git environment
Open the Eclipse preferences again and switch to the **Team - Git - Configuration** page. Stay on the first tab **User setting**. Create two new entries with the **New Entry...** button on the bottom. The first entry should be **user.name** as key with your real name (first and last name), the second key **user.email** with the email address you used when creating your GitHub user.

![Preparing the Git environment](images/git_config_environment.png)

###Checking out the sources
In order to start your development, you need to check out the JCrypTool sources from the Git repositories. All JCrypTool Core projects are required. Those projects contain the JCrypTool platform as well as some basic plug-ins required by the JCrypTool platform. All JCrypTool Crypto projects in the second repository are optional. Those projects contain the crypto plug-ins. We strongly recommend checking out both repositories and all contained projects.

To check out all JCrypTool projects you have to create new repository locations for both repository URLs in the **Git Repository Exploring** perspective. Switch to this perspective and add the two URLs with the help of the **Clone a Git repository and add the clone to this view** wizard in the **Git Repositories** view.

The first page of the wizard requires only the URI of the Git repository:

* Core: git@github.com:jcryptool/core.git
* Crypto: git@github.com:jcryptool/crypto.git

Simply copy and paste one of the URIs into the URI textfield, all the other fields are extracted automatically from this information. Do not change any of the values automatically generated, even keep the User git! The only thing you have to do is to deselect the **Store in Secure Store** checkbox on the bottom of the page. Do not provide any password here and click on **Next** to continue to the next page.

![Clone Git Repository (1)](images/git_clone_wizard_1.png)

Now a dialog will pop up, asking for your GitHub password. This is the passphrase you provided for your SSH2 key, **not** your GitHub password. Simply enter it. The branches textfield will be updated with our branch information. Keep the selections and click on **Next** to continue.

![Clone Git Repository (2)](images/git_clone_wizard_2.png)

The third page asks for the directory to store the Git repository on your computer. You can keep the suggested default or change it. Do not use your current Eclipse workspace as Git repository; always store it in a different directory. You should activate the checkbox *Import all existing projects after clone finishes* which imports all projects right away. Keep the other information and click on **Finish**.

![Clone Git Repository (3)](images/git_clone_wizard_3.png)

This updates the **Git Repositories** view with the repository just added. 

In case you have not checked the *Import all existing projects after clone finishes* checkbox before, you need to continue with the following import procedure:

Simply right click on the created entry and select **Import Projects...**.

![Importing projects (1)](images/git_import_projects_1.png)

Keep all information on the first wizard page and click on **Next** to continue.

![Importing projects (2)](images/git_import_projects_2.png)

The second page lists all discovered projects. Since we need all of them click on **Finish** to start the import process.

![Importing projects (3)](images/git_import_projects_3.png)

**That's it!** All projects are now available in your local workspace. In case you are interested in both JCrypTool repositories you need to clone the other repository as well; simply repeat all the steps described in the **Checking out the sources** section above.

When you are done you should check your workspace: a yellow exclamation mark in a feature project (these projects normally end with **.feature**) indicates that one or more (required) plug-ins are missing. In this case open the feature in the **Feature Manifest Editor**, switch to the **Plug-ins** tab and make sure that all listed JCrypTool plug-ins are available in your workspace.

From time to time, new projects are added to our repository. In this case you should simply repeat the import projects steps described above to import the new projects.

**At this point ignore any warning in the feature projects org.jcryptool.core.dependencies.feature and org.jcryptool.core.dependencies.nl_de.feature. We will fix that later.**

##Updating the push to upstream configuration for EGit 1.0
**This part is only required for EGit 1.0 users. We strongly recommend to always use the latest EGit version, which does not require the following configuration.**

EGit 1.0 pushes all branches, included all local branches, by default when there is no explicit push to upstream configuration. To avoid that, you must update your push to upstream configuration individually for both (**core and crypto**) repositories.

To do that, right click on one of the projects residing in the **core** repository (like *org.jcryptool.core*) in the *Package Explorer*. Choose **Team - Remote - Configure Push to Upstream...**. A dialog opens. Click **Advanced** in the **Ref mapping** section at the bottom to make the **Edit (Advanced)** button visible. Click this button and wait for the dialog to initialize. Simply select **master [branch]** in the first drop down box **Source ref** at the top. This automatically updates the **Destination ref** drop down box with **refs/heads/master.** Click the **Add spec** button next to this drop down box, then **Finish** and finally **Save** to close the other dialog as well.

Repeat these steps exactly for one of the **crypto** repository projects (like *org.jcryptool.analysis*).

![Configuring push to upstream](images/configure_push_to_upstream.png)

##Setting up a target platform
At this point, JCrypTool might already work/run in your environment. However, we strongly recommend setting up a target platform. This setup process requires only some manual steps. It is optional when you are using Eclipse 3.7.x as IDE, but is required with all other Eclipse versions.
In case you do not want to setup a target platform you might continue with the next step. This however requires that a version of [Eclipse GEF](http://www.eclipse.org/gef/), the **Graphical Editing Framework**, including **Draw2d** is included in your Eclipse installation. GEF is included in the **Eclipse for RCP and RAP Developers** package, but might be missing in other editions. In this case use the Juno Update Site to add GEF (and automatically its dependencies) to your environment. You do need GEF to compile/ run JCrypTool. Besides that, without a target platform JCrypTool will not be fully translated since all the Eclipse translations will not be available in your environment.

1. Open the **jcryptool.target** file in the **org.jcryptool.product** project. This will take some time since all our target plug-ins must be resolved first.
2. After all plug-ins are resolved (see the progress indicator in the lower right), simply click the **Set as Target Platform** link in the upper right. This again will take some time.

![Starting JCrypTool in your Eclipse environment (IDE)](images/setup_target_platform.png)

At this point, no build errors should be left. The two features **org.jcryptool.core.dependencies.feature** and **org.jcryptool.core.dependencies.nl_de.feature** should be clear, no warnings left. Otherwise redo the first two steps from the list above.
##Starting JCrypTool in your Eclipse environment (IDE)
Open the file **jcryptool.product** file located in the **org.jcryptool.product** project with the **Product Configuration Editor**. Simply click on the **Launch an Eclipse application** link in the lower left on the first page. This starts JCrypTool and creates a run menu entry.

![Setting up the product configuration](images/setup_product_configuration.png)

**This first run might stop with an error message.** To fix this, open the run menu and select the created run menu entry (normally named **jcryptool.product**). Switch to the **Plug-ins**  tab and click the **Add required plug-ins** button. This will add the platform dependent plug-ins to your configuration. This step is only required the first time.

JCrypTool will be launched in the language defined in your operating systems regional settings. Follow the instructions provided [[here|Changing-the-JCrypTool-Runtime-Language]] to switch the active language.

**Important:** From time to time, new plug-ins or features will be added to the default JCrypTool configuration. After checking out those projects and/ or updating the corresponding features, you must use the **Launch an Eclipse application** link again to update your run entry configuration (otherwise the projects will be available in your workspace but won't be available during JCrypTool runtime). Remember to click the **Add required plug-ins** button after that.

##Resources
JCrypTool development requires Java, Eclipse and Git knowledge. Use the following pages which provide additional information which we do not cover in the JCrypTool developers' documentation.

###Eclipse

* [Eclipse](http://www.eclipse.org)
* [Eclipse Community Forums](http://www.eclipse.org/forums)
* [Eclipse Live](http://live.eclipse.org/)
* [Eclipse Resources](http://www.eclipse.org/resources/)
* [Eclipse Wiki](http://wiki.eclipse.org/index.php/Main_Page)

###Git

* [EGit](http://www.eclipse.org/egit)
* [EGit Tutorial](http://eclipsesource.com/blogs/tutorials/egit-tutorial)
* [EGit User Guide](http://wiki.eclipse.org/EGit/User_Guide)
* [Git](http://git-scm.com/)
* [Git Tutorial](http://www.vogella.de/articles/Git/article.html)
* [Git with Eclipse (EGit) Tutorial](http://www.vogella.de/articles/EGit/article.html)
* [Git Community Book](http://book.git-scm.com/)
* [Pro Git](http://progit.org/book/)

###Java

* [Java Technology](http://www.oracle.com/technetwork/java/index.html)

###Coding Conventions

* [Eclipse Development Conventions and Guidelines](http://wiki.eclipse.org/index.php/Development_Conventions_and_Guidelines)
* [Code Conventions for Java](http://www.oracle.com/technetwork/java/codeconv-138413.html)