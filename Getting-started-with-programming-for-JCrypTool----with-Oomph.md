# Getting started with programming for JCrypTool

Overview of programs you will use:

- **Java** is the programming language (version 11 or newer), building on top of the Eclipse Rich Client Platform (RCP).
- **Eclipse** is the integrated development environment (IDE) we use.
- **Git** is the version control system we use.

Both programs, Java and Eclipse, need to be installed. Git is integrated in Eclipse and has a graphical interface. 

Don't worry, the whole process is almost fully automated.
The only prerequisite is Java. If you don't have Java installed already, [visit this page for instructions](https://github.com/jcryptool/core/wiki/Install-the-Java-Software-Development-Kit).

## Install the Eclipse IDE for JCrypTool via Oomph:

**Download the Eclipse installer, called "Oomph"** -- [For Windows](http://www.eclipse.org/downloads/download.php?file=/oomph/products/eclipse-inst-win64.exe) **|** [For OS/X](http://www.eclipse.org/downloads/download.php?file=/oomph/products/eclipse-inst-mac64.dmg) **|** [For Linux](http://www.eclipse.org/downloads/download.php?file=/oomph/products/eclipse-inst-linux64.tar.gz)

... and start it. Your operating system should find it via search for "Oomph" or "Eclipse installer".

- The "simple mode" is probably where you start. Go to the advanced mode via the top right corner <a href="https://raw.githubusercontent.com/wiki/jcryptool/core/images/OomphAdvanced.gif" target="_blank">(or see this GIF)</a>.
- Copy this URL (right click → "Copy link address"): [↪ Setup File URL ↩](https://raw.githubusercontent.com/jcryptool/core/core-infrastructure/org.jcryptool.core/ide/JCTIDEConfiguration.setup). The following button should appear, top right: ![](images/OomphGetUrlBtn.png). Click it.
  - *This tells Oomph what to install, directly from a file in our git repositories on github!*
- Configure the installation location. "Show all variables" (bottom left) can be useful.
  - *The defaults should be fine. They install Eclipse under `<Your-Home-Folder>/rcp-latest`.* 
  - *If you already have JCrypTool cloned with git at the specified location, it will not be overwritten. However, the branch "develop" may be checked out.*

Then, follow the instructions and accept all licenses. The fully configured IDE should start up some time down the road; when that happens, Oomph can be safely closed ("Finish"). After Eclipse starts up (5-10 seconds), it will continue with the automated setup; this can take quite some time. Tea time ☕  !

After the setup has completed, you can test whether JCrypTool can be started directly from the source code!
In the left Navigation bar, locate the project **"org.jcryptool.product"** and open the file **"jcryptool.product"**. Click the following button: ![](images/launchbtn.png)

JCrypTool should now start:

<center><img src="images/JCTStart.png"/></center>

From here on, you can change code in all the project and see the effect via clicking that <img alt="Play" src="https://www.iconsdb.com/icons/preview/green/video-play-xxl.png" width="14px"/> button (or the one in the top bar)! 

You will see, JCrypTool is a very big project with many subprojects. Don't hesitate to ask for help in our gitter channel (basically a chatroom; see below).

## When in doubt...

- You can reach us most of the time in our gitter channel: https://gitter.im/dschadow/jcryptool . This should be the quickest way to get help
- To report bugs with this process, you could also open an issue here: https://github.com/jcryptool/core/issues . Screenshots can be copy-pasted and are welcome. 
