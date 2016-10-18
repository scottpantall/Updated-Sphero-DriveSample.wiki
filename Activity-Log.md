Especially when starting a new project with new technology, I will spend more time reading and researching than coding. This obviously isn't reflected in my commits so I will add a comment here each time I work on this project like this...

**10/18/16:** Found out what I found out yesterday was wrong but I'm not sure why. That modification is gone now. What I did find out was that the gradle.build file for the DriveSampleApp module was not pointing to the right location for RobotLibrary.jar (where all the juicy Sphero stuff is) so I fixed it in my project AND submitted pull request through Github in the Orbotix project. My path to discovery went something like this...
* Confident in my modifications from yesterday I go to start updating MainActivity.java but I notice some packages are not importing correctly.
* I start to wonder if I know what I'm doing. Do I really know how to use libraries in Java? in Android Studio? Unable to find an answer I freak out a little and consider taking up knitting instead of programming.
* I post an [issue to the Orbotix project on Github](https://github.com/scottpantall/Updated-Sphero-DriveSample/issues/1) hoping it's a useful thing to do for all involved.
* Frustrated, I decide to start a new project from scratch using the HelloWorld sample app as my guide. This causes me to notice the difference in the gradle.build file.
* Make changes to DriveSample app. Run app. It works! I close my issue on the Orbotix project. I push my code and pat myself on back.

**10/17/16:** Found out I need to add another section to my build.gradle file cuz it couldn't find the com.android.application plugin. That took longer than I expected.

**10/13/16:** Made a valiant attempt to understand what Gradle is and how to use it. Found some useful resources:
* To check what SDK Versions and Build Tool Versions are available, right-click on the module and select "Open Module Settings" like this https://www.youtube.com/watch?v=qIANPlNsDG4. This will also allow you to make changes to your build.gradle file with easy to use drop-down menus and such.
* Comments in the code make it easier to understand (crazy I know!). These will be in every build.gradle file I have until I understand what is going on all the time: https://developer.android.com/studio/build/index.html#module-level
* If you want to know everything about Gradle and you have more time than I have, there's a FREE e-book: https://gradle.org/getting-started-android-build/
* Now that I know how to update my Gradle build I need to know why I would do such a thing: https://medium.com/google-developers/picking-your-compilesdkversion-minsdkversion-targetsdkversion-a098a0341ebd#.81f4m9dv4
* The Android Dashboard is a great resource to figure out which versions are being used in the world: https://developer.android.com/about/dashboards/index.html

**9/2/16:** Narrowed the scope of the project to only modify the DriveSample app. Updated Mercurial so SourceTree would stop yelling at me. http://stackoverflow.com/questions/38499669/after-sourcetree-update-a-security-warning-asks-me-to-renew-mercurial

**8/23/16:** Started this activity log.