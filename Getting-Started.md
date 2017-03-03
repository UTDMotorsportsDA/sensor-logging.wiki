## Getting Started with IntelliJ IDEA in Windows

This is a guide to getting started with Data Acquisition software development in Windows using the IntelliJ IDEA IDE. The process should be roughly the same with other operating systems, and it's ultimately your choice to substitute different tools, as long as your workflow works with the rest of the team. That being said, the repository is already set up for IDEA and ready to go (after one 30-second addition). Basically, use discretion. Let's begin!

#### Download

First things first, download these 3 installers (~550 MB):
* [Java SE Development Kit 8 (JDK 8)](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) - Accept the license agreement and choose the "Windows x64" version.
* [Git](https://git-scm.com/downloads) - This is what IDEA uses to integrate with GitHub, we won't touch the command line.
* [IntelliJ IDEA Community Edition](https://www.jetbrains.com/idea/download/) - A Java IDE that's free, fully featured, user-friendly, and available for Windows, Mac, and Linux

#### Installation

We need to leave IDEA until the end, so let's start with the JDK:

Navigate to your downloads folder and run ```jdk-8u121-windows-x64.exe``` (or some similar name). It may take a second, wait for the installer to come up and click "Next" until it's done. You may see this:

*JDK INST GLITCH IMAGE*

The default installation location is fine, or you can move it if you want. To continue, click the sliver of a "Next" button in the top right of this window.

Once the JDK installer is done, ignore "Next Steps" and close the window.

Time for Git!

From the same download folder, run ```Git-2.12.0-64-bit.exe``` or similar. Keep clicking "Next" through the defaults until you see this:

*GIT FIN IMAGE*

Uncheck "View Release Notes" and click "Finish". Congrats, you now have Git installed on your computer!

Finally, on to the IDE.

Same as before, but this installer is named something like ```ideaIC-2016.3.4.exe```. Click "Next" until you see this screen:

*IDEA ASSOCIATIONS IMAGE*

You may optionally select the 32-bit and/or 64-bit launchers, or neither of them. I won't tell you how to live. The .java association is recommended, but not needed for this project. Once you're happy with your choices, click "Next", then "Install".

*IDEA FIN IMAGE*

Select "Run IntelliJ IDEA Community Edition" and click "Finish". Installation is done, let's move on to setup!

#### Setup

When IDEA starts up, click "OK" to confirm you don't want to import settings from a previous version. This should be on your screen:

*IDEA CUSTOMIZE IMAGE*

Again, "Skip All and Set Defaults" is the way to go. You can change the theme and plugins if you want, but **do not** disable Ant, Git, or GitHub. If you later find you need a plugin that's been disabled, IntelliJ makes it pretty simple.

*IDEA WELCOME IMAGE*

Tada! This is what you'll see from now on when IDEA starts and no project is open. We need to configure a couple of options (bottom right). Navigate to Settings.

*IDEA SETTINGS NAV IMAGE*

Go to Version Control -> Git

*IDEA GIT IMAGE*

Check that "Path to Git executable:" at the top looks something like the one here. Click "Test" to be certain it's set properly. Click "OK", which will take you back to the inital screen.

Next step: downloading the project. Select "Check out from Version Control" and choose GitHub

*IDEA VCS IMAGE*

Change "Auth Type:" to Password and enter your credentials. Unclick "Save credentials" if you don't want your password stored.

*IDEA GIT LOGIN IMAGE*

Enter the URL to the team GitHub repository (https://github.com/UTDMotorsportsDA/sensor-logging.git) and test to be sure it connects.


*IDEA CLONE IMAGE*

Click "Clone" to download the project and "Yes" when asked to open it. What you see next is actually the project open, but none of IDEA's tool windows are visible. Hover over the bottom left icon and select "Project" to see the file structure inside the "sensor-logging" folder.

*IDEA PROJECT IMAGE*

Double-click the file ```build.xml``` to open it and IDEA will recognize it as a project build file. Don't change anything, that's all we needed.

Next, go to File -> Other Settings -> Default Project Structure so we can tell IDEA where the JDK was installed earlier.

*IDEA DPS NAV IMAGE*

Click "New" and choose JDK

*IDEA JDK*

*IDEA JDK SELECT*

Select the ```jdk1.8x_xxx``` (**NOT** jre) folder, mine installed to ```C:\Program Files\Java\jdk1.8.0_121```. Click "OK". Click "OK" again and you should be back on the project screen. One more step, then you'll be ready to compile, run, commit, and push code to the GitHub repository!