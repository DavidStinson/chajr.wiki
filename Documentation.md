This documentation is also available in the terminal, just run the `chajr -h` command

    Usage: chajr [-e] [-h] [-p] [-v] [-b | -n ]
                 [-l | -r <remote-repository-path>]
                 <dirtocreate>
    
    Options:
     
      -b
          Creates the directory specified with only a README.md file
          inside of it. Cannot be used with the -n option.
     
      -e
          Opens the new directory in Visual Studio Code.
     
      -h
          Access the help dialog you're currently reading.
     
      -l
          Cannot be used simultaneously with the -r option. Creates a
          local git repository inside the new directory, and makes an
          initial commit.
     
      -n
          Builds a Node.js, Express, and MongoDB ready chajr. Cannot be
          used with the -b option
     
      -p
          Adds a .prettierrc configuration file in the project directory.
     
      -r <remote-repository-path>
          Cannot be used simultaneously with the -l option. Creates a
          local git repository inside the new directory, makes an initial
          commit, and pushes to the provided remote repository path.
     
      -v
          Shows current version info and what is included in its release.
     
    Example usage:
     
      chajr -nper https://github.com/exampleUser/exampleSite.git example
     
        This command creates a new directory called example in the working
        directory. Inside this directory, a Node/Express/MongoDB file
        structure will be built, and a Prettier configuration file added.
        A local git repo will be created, and an initial commit will be
        made to the provided github.com repo. Finally, the newly created
        project will be opened in Visual Studio Code.
     
      chajr -b -e -l exampleTwo
     
        This command creates a new directory called exampleTwo in the
        working directory. Inside this directory a README.md is created,"
        along with a local git repository. The exampleTwo directory is
        then opened in Visual Stuio Code