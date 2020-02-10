chajr can push to a remote repository with an initial commit after it has created your directory structure by specifying the -r option followed by the remote URL you want to designate as the origin. 

In the below image, an uninitialized GitHub repository has been created. The URL inside the red box should go after the -r option to designate it as the origin URL.

![Image of an uninitialized GitHub repository with a red box highlighting a valid origin URL](https://i.imgur.com/CdGLDVM.png)

The full command would look something like this (don't forget you could add additional options!)

    chajr -r https://github.com/DavidStinson/new.git newDirectory

chajr accepts both HTTPS and SSH remote repositories. Ensure you have taken steps to enable SSH on your machine if using an SSH URL.