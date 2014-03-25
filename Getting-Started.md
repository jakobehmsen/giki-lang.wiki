The current implementation of Giki requires JRE [_version 1.7_](http://www.oracle.com/technetwork/java/javase/downloads/jre7-downloads-1880261.html) or [_higher_](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html).

The simple Giki GUI (SGG) is designed to quickly get started with Giki. You can get SGG [**here**](https://github.com/jakobehmsen/giki-lang/releases/download/0.0.1/giki-gui.jar) as a jar file. Once you've downloaded SSG, then be aware that a "config.props" file is automatically created during startup of SSG in the directory resolved as the current directory. This implicates the need for a certain authorization level.

Now, try to start SSG. You should expect a screen looking like the following:

![SSG initial startup screen](https://raw.githubusercontent.com/jakobehmsen/giki-lang/master/resources/images/ssg-initial-startup-screen.png)

The screen is requesting the user to select a resource store. A resource store is basically just a directory in which files will be created via SSG. Go ahead and create a directory for your first Giki code. Then, click on "Select resource store..." and a directory chooser dialog pops up. Through this dialog, select the newly created directory. Now a "New Resource" button should emerge as illustrated below:

![SSG screen after first store selection](https://raw.githubusercontent.com/jakobehmsen/giki-lang/master/resources/images/ssg-screen-after-first-store-selection.png)

Click on "New Resource" to create a new Giki code resource file - then the screen of SSG should change into something looking like the following:

![SSG screen after first new resource](https://raw.githubusercontent.com/jakobehmsen/giki-lang/master/resources/images/ssg-screen-after-first-new-resource.png)

I.e. a new tab page is added which was given the name "workspace1". In the selected directory, a "workspace1.giki" should now exist.
Now, enter `"Hello World!"` and click "Run" - then you should see something similar to the following:

![SSG screen after first run](https://raw.githubusercontent.com/jakobehmsen/giki-lang/master/resources/images/ssg-screen-after-first-resource-run.png)

A row should appear in the bottom table. For this row, the two cells below the columns "Result" and "Output" are probably most interesting. Because Giki uses [goal-directed evaluation](https://github.com/jakobehmsen/giki-lang/wiki/Goal-directed), a run will either result in success or failure. Success is indicated via "Accepted" - and failure is indicated via "Rejected". In this case, the run was succesful. As to the "Output" cell, this cell consists of the topmost produced output of the run - which in this case is the single symbol "Hello World!".

If you now try to close SSG and restart it, you'll notice that your changes to the resource "workspace1" is kept - only the runs are cleared. SSG tries to make the persistence of resources transparent to the user.

At this point, you could check out [some further examples in Giki](https://github.com/jakobehmsen/giki-lang/wiki/Examples).

