chajr can also build the file structure for a Node/Express/MongoDB MVC app if the -n option is used. This suppresses chajr's normal functionality, and instead makes a file structure that looks like this:

    You, in your terminal:
    
    chajr -n MyFancyNewNodeProject
    
    This script:
    
    📂<-- Current Working Directory
     \
      📁MyFancyNewNodeProject (NEW!)
        \
        |
        |---📁bin (NEW!)
        |    \
        |     📄www (NEW!)
        |
        |---📁config (NEW!)
        |    \
        |     📄database.js (NEW!)
        |
        |---📁controllers (NEW!)
        |    \
        |     📄tktks.js (NEW!)
        |
        |---📁models (NEW!)
        |    \
        |     📄tktk.js (NEW!)
        |
        |---📁public (NEW!)
        |   |
        |   |---📁images (NEW!)
        |   |
        |   |---📁javascripts (NEW!)
        |   |
        |   |---📁stylesheets (NEW!)
        |        \
        |         📄main.css (NEW!)
        |
        |---📁routes (NEW!)
        |   |
        |   |---📄index.js (NEW!)
        |   |
        |   |---📄tktks.js (NEW!)
        |   |
        |   |---📄users.js (NEW!)
        |
        |---📁views (NEW!)
        |   |
        |   |---📁tktks (NEW!)
        |   |    \
        |   |     📄index.ejs(NEW!)
        |   |
        |   |---📁partials (NEW!)
        |   |
        |   |---📄error.ejs (NEW!)
        |   |
        |   |---📄index.ejs (NEW!)
        |
        |---📄.env (NEW!)
        |
        |---📄package.json (NEW!)
        |
        |---📄README.md (NEW!)
        |     (Includes the name of your project as a header and the 
        |      current date as a h4 subhead.)
        |
        |---📄server.js (NEW!)

### Whew, that's a lot!

Each file also contains some basic templating to get a head start on a project, the contents of which can be found [here](https://github.com/DavidStinson/chajr/wiki/File-Templates-and-Configuration#nodeexpressmongodb-templates).

The contents of the templates can be modified, and are typically found in the `/usr/local/etc/chajr/` directory. If they are not located there, check out the [Troubleshooting wiki page](https://github.com/DavidStinson/chajr/wiki/Troubleshooting).

## What's up with all the tktk?

Tktk makes it so the following search-and-replace functions can be carried out to replace every tktk in the project and have a fully customized application within minutes.

In VS Code conduct a workspace wide search and replace (`Command`+`Shift`+`H` in macOS or `Ctrl`+`Shift`+`H` on Windows and Linux) in this *exact* order:

**It is *extremely important* to ensure Match Case is *on* and that Match Whole Word is *off* when doing these searches! Not following this instruction will result in a broken app.**

1. Ensure you have a working app by starting a node server. If all pages are accessible (`localhost:3000/`, `localhost:3000/users`, `localhost:3000/tktks`) then proceed (maybe make a git commit first!)
2. Search for tktks. Replace these with a plural-all-lowercase word. For example: ducks.
3. Search for tktk. Replace these with a singular-all-lowercase word. For example: duck.
4. Search for Tktks. Replace these with a plural word starting with an uppercase letter. For example: Ducks. 
5. Search for Tktk. Replace these with a singular word starting with an uppercase letter. For example: Duck.
6. Change your filenames and directory names in a the same fashion. 
7. Ensure all pages are accessible and displaying properly. If there are issues, and you have a recent git commit it's a good idea to just run git stash and start over.
8. Done!