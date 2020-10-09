# Getting started with programming for JCrypTool

Overview of programs you will use:

- **Java** is the programming language (version 11 or newer), building on top of the Eclipse Rich Client Platform (RCP).
- **Eclipse** is the integrated development environment (IDE) we use.
- **Git** is the version control system we use.

Both programs, Java and Eclipse, need to be installed. Git is integrated in Eclipse and has a graphical interface. 

Don't worry, the whole process is almost fully automated.
The only prerequisite is Java 11. If you don't have Java installed already, [visit this page for instructions](https://github.com/jcryptool/core/wiki/Install-the-Java-Software-Development-Kit).

## Install the Eclipse IDE for JCrypTool via Oomph:

**Download the Eclipse installer, called "Oomph"** -- [For Windows](http://www.eclipse.org/downloads/download.php?file=/oomph/products/eclipse-inst-win64.exe) **|** [For OS/X](http://www.eclipse.org/downloads/download.php?file=/oomph/products/eclipse-inst-mac64.dmg) **|** [For Linux](http://www.eclipse.org/downloads/download.php?file=/oomph/products/eclipse-inst-linux64.tar.gz)

... and start it.

- The "simple mode" is probably where you start. Go to the advanced mode via the top right corner ![](images/menubtn.png) <a href="https://raw.githubusercontent.com/wiki/jcryptool/core/images/OomphAdvanced.gif" target="_blank">(or see this GIF)</a>.
  - *When asked if you wish to keep the installer in a permanent location, click "No"*.
- [Copy this URL to your clipboard (right click → "Copy link address")](https://raw.githubusercontent.com/jcryptool/core/core-infrastructure/org.jcryptool.core/ide/JCTIDEConfiguration.setup). There is no need to paste it anywhere -- the installer will detect it in your clipboard.
- In the installer, this button should be visible now, top right corner: ![](images/OomphGetUrlBtn.png). Click it. You should see the final configuration page now.

----------------------- ------------------------------------
The installer now is almost ready but wants to know where to install things on your computer. In the bottom left corner, check the box labeled "show advanced options".

You may choose 
- the **"Installation folder name"** (*e.g. JCT-Eclipse*)
- the **"Root install folder"** (*the location where JCT-Eclipse would be created*).
- the **"JCT git root directory"**. If it is empty, `C:\Users\<Your-User>\git` is a fine choice. (*where the JCrypTool git repositories are cloned into. If you wish to use existing git clones, choose their containing folders. Their "develop" branches may get checked out in the process.*)

The safest approach would be not to change more
variables than indicated here, but advanced programmers can experiment with the other options. 

**It not a good idea to change folders to something like `C:\Program Files\<etc>`.** Rather, let everything install itself into your Home directory, e.g. `C:\Users\<Your-User>\...`.

----------------------------------------------------------------

Then proceed ("Next" buttons on the following pages) follow any instructions and accept all licenses. The fully configured IDE should start up some time down the road; when that happens, Oomph can be safely closed ("Finish"). After Eclipse starts up (5-10 seconds), it will continue with the automated setup; this can take quite some time. Tea time ☕  !

After the setup has completed, you can test whether JCrypTool can be started directly from the source code!
In the left Navigation bar, locate the project **"org.jcryptool.product"** and open the file **"jcryptool.product"**. Click the following button: ![](images/launchbtn.png)

JCrypTool should now start:

<center><img src="images/JCTStart.png"/></center>

[(or see this Troubleshooting entry)](https://github.com/jcryptool/core/wiki/Getting-started-as-a-JCrypTool-Developer#the-run-button-does-not-work-directly)

From here on, you can change code in all the project and see the effect via clicking that <img alt="Play" src="https://www.iconsdb.com/icons/preview/green/video-play-xxl.png" width="14px"/> button (or the one in the top bar)! 

You will see, JCrypTool is a very big project with many subprojects. Don't hesitate to ask for help in our gitter channel (basically a chatroom; see [below](https://github.com/jcryptool/core/wiki/Getting-started-as-a-JCrypTool-Developer#when-in-doubt)).

----------------------------------------------------------------

## Troubleshooting

### I don't find the IDE when trying to start it up the second time / it looks different

With the default settings, your Eclipse workspace and the git repositories are installed in `<Home-Directory>/JCT-Eclipse`. Verify this or look for a similar location. This depends on what you put into the wizard before.

- Start eclipse as such: `<Home-Directory>/JCT-Eclipse/eclipse/eclipse` (or similar).
- If you are asked for a workspace at startup of Eclipse, try putting `<Home-Directory>/JCT-Eclipse/ws` or `/workspace` (or similar).



### The "Run" button does not work directly

**Maybe the run button needs a bit of starting help:** If there is a warning like this:

![](images/jctstart_warning.png)

Then click the **drop-down next to the green start button in the Menu bar**, select "Run Configurations...", switch to the Tab "Plugins", select the following drop-down menu entry, and then "Apply" (and "Run"):

![](images/jctstart-features.png)


## FAQ

- **Q:** How do I start JCrypTool in another language, e.g. in German?
  - **A:** Next to the green "Run" button, click the downward arrow and select "Run Configurations...". Then, clone the current JCT run configuration and proceed as seen in this screenshot (i.e. put a command line argument `-data de` for German, `en` for English): [German launch configuration screenshot](https://raw.githubusercontent.com/wiki/jcryptool/core/images/german-launch-config.png)


## When in doubt...

- You can reach us most of the time in our gitter channel: https://gitter.im/dschadow/jcryptool . This should be the quickest way to get help
- To report bugs with this process, you could also open an issue here: https://github.com/jcryptool/core/issues . Screenshots can be copy-pasted and are welcome. 
