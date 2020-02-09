This documentation is also available in the terminal, just run the `chajr -h` command

    Usage: chajr [-b] [-e] [-h] [-l | -r <remote-repository-path>]
                 <dirtocreate>
     
    Common options:
     
      -b
          Creates the directory specified with only a README.md file
          inside of it.
     
      -e
          Opens the new directory in Visual Studio Code.
     
      -h
          Access the help dialog you're currently reading.
     
      -l
          Cannot be used simultaneously with the -r option. Creates a
          local git repository inside the new directory, and makes an
          initial commit.
    
      -r <remote-repository-path>
          Cannot be used simultaneously with the -l option. Creates a
          local git repository inside the new directory, makes an initial
          commit, and pushes to the provided remote repository path.
    
      -v
          Shows current version info and what is included in its release.