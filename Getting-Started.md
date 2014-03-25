The current implementation of Giki requires [_JRE 1.7_](http://www.oracle.com/technetwork/java/javase/downloads/jre7-downloads-1880261.html) or [_newer_](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html).

The simple Giki GUI (SGG) is designed to quickly get started with Giki. You can get SGG [**here**](https://github.com/jakobehmsen/giki-lang/releases/download/0.0.1/giki-gui.jar) as a jar file. Once you've downloaded SSG, then be aware that a "config.props" file is automatically created during startup of SSG in the directory resolved as the current directory. This implicates the need for a certain authorization level.

Now, try to start SSG. You should expect a screen looking like the following:

![SSG initial startup screen](https://raw.githubusercontent.com/jakobehmsen/giki-lang/master/resources/images/ssg-initial-startup-screen.png)

The screen is requesting the user to select a resource store. A resource store is basically just a directory in which files will be created via SSG. Go ahead and create a directory for your first Giki code. Then, click on "Select resource store..." and a directory chooser dialog pops up. Through this dialog select newly created directory. Now a "New Resource" button emerges as illustrated below:

![SSG screen after first store selection](https://raw.githubusercontent.com/jakobehmsen/giki-lang/master/resources/images/ssg-screen-after-first-store-selection.png)

Click on "New Resource" to create a new Giki code resource file - then the screen of SSG should change into something looking like the following:

![SSG screen after first new resource](https://raw.githubusercontent.com/jakobehmsen/giki-lang/master/resources/images/ssg-screen-after-first-new-resource.png)

I.e. a new tab page is added which was given the name "workspace1". In the selected directory, a "workspace1.giki" should now exist.
Now, enter `"Hello World!"` and click on "Run" - then you should see something similar to the following:

![SSG screen after first run](https://raw.githubusercontent.com/jakobehmsen/giki-lang/master/resources/images/ssg-screen-after-first-run.png)

