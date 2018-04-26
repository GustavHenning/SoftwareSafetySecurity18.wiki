The JPF-Core exercises are located within the jpf-core folder in the root of the directory. This project is too big for github, clone it according to the slides within the your/path/to/SoftwareSafetySecurity18 directory and then build it to make sure you build the jar file necessary for compilation. 

Open eclipse with the workspace directory your/path/to/SoftwareSafetySecurity18

Create a new problem like this:

![](https://i.imgur.com/QyvWbXw.png)

![](https://i.imgur.com/Rerw6Rf.png)

# To build the project

The JPF-Core uses streams added very recently. If you use an older version of your JRE you're going to get errors about symbols related to sun. What you need to do is download the latest jdk (http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). I put mine in the lib folder (but it isnt uploaded to github) and then configured my build like this:
![](https://i.imgur.com/nWqKtL1.png)

You should be able to see the 

> 
      [jar] Building jar: /afs/kth.se/home/g/h/ghenning/git/SoftwareSafetySecurity18/jpf-core/build/RunJPF.jar
      [jar] Building jar: /afs/kth.se/home/g/h/ghenning/git/SoftwareSafetySecurity18/jpf-core/build/RunTest.jar
>BUILD SUCCESSFUL
>Total time: 981 milliseconds

You can now run the files like run.sh in the jpf directory.

Your eclipse should look something like this


![](https://i.imgur.com/9jkQXMO.png)

> ghenning@red-10:~/git/SoftwareSafetySecurity18/jpf$ bash run.sh HelloWorld
> JavaPathfinder core system v8.0 - (C) 2005-2014 United States Government. All rights reserved.


> ====================================================== system under test
> HelloWorld.main()

> ====================================================== search started: 4/26/18 3:46 PM
> I won't say it!

> ====================================================== results
> no errors detected

> ====================================================== statistics
> elapsed time:       00:00:00
> states:             new=1,visited=0,backtracked=1,end=1
> search:             maxDepth=1,constraints=0
> choice generators:  thread=1 (signal=0,lock=1,sharedRef=0,threadApi=0,reschedule=0), data=0
> heap:               new=348,released=11,maxLive=0,gcCycles=1
> instructions:       3164
> max memory:         481MB
> loaded code:        classes=60,methods=1324

> ====================================================== search finished: 4/26/18 3:46 PM
> ghenning@red-10:~/git/SoftwareSafetySecurity18/jpf$ 
>  
