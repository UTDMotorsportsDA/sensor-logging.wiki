## Getting Started with IntelliJ IDEA in Windows

This is a guide to getting started with Data Acquisition software development in Windows, using the IntelliJ IDEA IDE. The process should be roughly the same with other operating systems, and it's ultimately your choice to substitute different tools, as long as your workflow integrates with the team. That being said, the repository is already set up for IDEA and ready to go (after one 30-second addition). Basically, use discretion. Let's begin!

One more thing: If you don't have a GitHub account, [go create one](https://github.com/) and send your username to Brian Tilley to be added. Only then will you be able to push (upload) changes to the repository.

### Download

First things first, download these 3 installers (~550 MB):
* [Java SE Development Kit 8 (JDK 8)](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) - Accept the license agreement and choose the "Windows x64" version.
* [Git](https://git-scm.com/downloads) - This is what IDEA uses to integrate with GitHub, we won't touch the command line.
* [IntelliJ IDEA Community Edition](https://www.jetbrains.com/idea/download/) - A Java IDE that's free, fully-featured, user-friendly, and available for Windows, Mac, and Linux

### Installation

We need to leave IDEA until the end, so let's start with the JDK:

Navigate to your downloads folder and run ```jdk-8u121-windows-x64.exe``` (or some similar name). It may take a second, wait for the installer to come up and click "Next" until it's done. You may see this:

![img](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/jdk_inst_glitch.PNG)

The default installation location is fine, or you can move it if you want. To continue, click the sliver of a "Next" button in the top right of this window.

Once the JDK installer is done, ignore "Next Steps" and close the window.

Time for Git!

From the same download folder, run ```Git-2.12.0-64-bit.exe``` or similar. Keep clicking "Next" through the defaults until you see this:

![img](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/git_fin.PNG)

Uncheck "View Release Notes" and click "Finish". Congrats, you now have Git installed on your computer!

Now, the IDE.

Find the file, same as before, but this installer is named something like ```ideaIC-2016.3.4.exe```. Click "Next" until you see this screen:

![img](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_associations.PNG)

You may optionally select the 32-bit and/or 64-bit launchers, or neither of them. I won't tell you how to live. The .java association is recommended, but not needed for this project. Once you're happy with your choices, click "Next", then "Install".

![img](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_fin.PNG)

Select "Run IntelliJ IDEA Community Edition" and click "Finish". Installation is done, let's move on to setup!

### Setup

When IDEA starts up, click "OK" to confirm you don't want to import settings from a previous version. This should now be on your screen:

![img](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_customize.PNG)

Again, defaults are the way to go. You can change the theme and plugins if you want, but **do not** disable Ant, Git, or GitHub. If you later find you need a plugin that's been disabled, IntelliJ makes it pretty simple to fix.

![img](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_welcome.PNG)

Ta-da! This is what you'll see from now on when IDEA starts and no project is open. We need to configure a couple of options (bottom right). Navigate to Settings.

![img](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_settings_nav.png)

Go to Version Control -> Git

![img](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_git.PNG)

Confirm "Path to Git executable:" at the top looks something like the one here. Click "Test" to be certain it's set properly. Click "OK", which will take you back to the initial screen.

Next step: downloading the project. Select "Check out from Version Control" and choose GitHub

![img](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_vcs.png)

Change "Auth Type:" to Password and enter your credentials. Unclick "Save credentials" if you don't want your password stored.

![img](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_git_login.png)

Enter the URL to the team GitHub repository (https://github.com/UTDMotorsportsDA/sensor-logging.git) and test to be sure it connects.

![img](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_clone.PNG)

Click "Clone" to download the project and "Yes" when asked to open it. What you see next is actually the project open, but none of IDEA's tool windows are visible. Hover over the bottom left icon and select "Project" to see the file structure inside the "sensor-logging" folder.

![img](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_project.png)

Double-click the file ```build.xml``` to open it and IDEA will recognize it as a project build file. Don't change anything.

Next, go to File -> Other Settings -> Default Project Structure so we can tell IDEA where the JDK was installed earlier.

![img](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_dps_nav.png)

Click "New" and choose JDK

![img](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_jdk_select.png)

Select the ```jdk1.8x_xxx``` (**NOT** jre) folder, mine installed to ```C:\Program Files\Java\jdk1.8.0_121```. Click "OK". Click "OK" again and you should be back on the project screen. One more step, then you'll be ready to compile, run, commit, and push code to the GitHub repository!

The final piece before being ready to compile is the build.properties file. To create it, click on Build -> Generate Ant Build

![img](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_gen_build.png)
![img](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_gen_build1.png)

Make sure to switch the first option to "Generate single-file ant build" and deselect "Enable UI forms compilation". Click OK, and you should now have ```sensor-logging.xml``` and ```sensor-logging.properties``` in the sensor-logging folder.

All that's left is to delete ```sensor-logging.xml``` and rename ```sensor-logging.properties``` to ```build.properties``` by right-clicking. Each will pop up a dialog, click "OK" for deleting and "Refactor" for renaming.

![delete](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_delete.png)

![rename](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_rename.png)

Done. You're now ready to develop software for the Data Acquisition team!

### Compile

Let's compile and run Hello World once, just to see how it's done. In the project tool window (left), double-click on Main.java (highlighted in gray), located under source/edu/utdallas/utdmotorsports/pit/.

![pit main](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_pit_main.png)

Add your own version of hello world:

![hello world](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_hello_world.png)

Now we're ready to compile. The Ant build, ```build.xml```, will automatically clean old compiled files from the project before compiling fresh, so there's never a reason to delete any of the output. To build the entire project, click on Build -> sensor-logging -> all

![build](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_build.png)

At the very bottom, you should see a message reading "Ant build completed successfully".

### Execute

Because changes were just made to the pit software, we're interesting in running pit.jar. Right click and run, then you'll see the console output in the bottom tool panel.

![run](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_run.png)

![output](https://github.com/UTDMotorsportsDA/sensor-logging/blob/master/images/idea_output.png)

Note that the file car_sim.jar is also created by the Ant build. For any code that depends on communication with the Data Controller, you can run car_sim.jar before pit.jar.

### *Fin.*

This concludes the Getting Started tutorial. If you have any questions or get stuck beyond what Google can solve, please contact Brian Tilley.