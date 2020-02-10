Fair warning - this install method can be error-prone, and by using it, you lose the option of auto-updates. Read over these instructions and be sure you know what you're getting into if you go this route. If things go wrong, it's up to you to fix them.

1. Chair references plain text files that you'll need to create as templates to build files when it runs. Place these files in any directory with user-level read permissions. The default template for these files can be found [here](https://github.com/DavidStinson/chajr/wiki/File-Templates-and-Configuration) - these provide a good starting point for your templates. Make sure you keep the path to these files handy, you'll need them later.

2. Download or clone chajr from GitHub to your computer.

3. In the terminal, navigate into your new chajr directory.

4. Open the chajr script and navigate to the `build()` function. For each occurrence within the `build()` function, replace the text between `cat` and `>>` with the **full path** to your corresponding template file, surrounded by quotes. 

5. `mv` [chajr](http://chajr.sh) into a `$PATH` directory.

5.1. Unsure of what your `$PATH` directories are? Run the `echo $PATH` command, or learn more [here](https://medium.com/@jalendport/what-exactly-is-your-shell-path-2f076f02deb4).

    $ echo $PATH
     /usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin

In the above output, the `$PATH` directories are:
`/usr/local/bin` 
`/usr/bin` 
`/bin` 
`/usr/sbin` and 
`/sbin`

5.2. If the `/usr/local/bin` directory is among your `$PATH` directories, it is likely a suitable location for chajr. As long as you've followed step 1, you can run the below command to place it there.

    mv chajr /usr/local/bin

5.3. If you lack permission to write to your chosen `$PATH` directory, check if you have a `$PATH` in your home directory that you have write access to, and place chajr there. If you don't, [learn more about $PATH](https://medium.com/@jalendport/what-exactly-is-your-shell-path-2f076f02deb4) and set up your own.