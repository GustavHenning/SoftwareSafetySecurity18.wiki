The JPF-Core exercises are located within the jpf-core folder in the root of the directory.

Open eclipse with the workspace directory your/path/to/SoftwareSafetySecurity18

Create a new problem like this:

![](https://i.imgur.com/QyvWbXw.png)

![](https://i.imgur.com/Rerw6Rf.png)

# To build the project

If you use an older version of your JRE you're going to get errors about symbols related to sun. What you need to do is download the latest jdk (http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). I put mine in the lib folder (but it isnt uploaded to github)
and then configured my build like this:
![](https://i.imgur.com/nWqKtL1.png)


The JPF-Core uses streams added very recently. 