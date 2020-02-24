chajr can also build the file structure for a Node/Express/MongoDB app if the -n option is used. This suppresses chajr's normal functionality, and instead makes a file structure that looks like this:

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

If following a typical Model-View-Controller style, the following search-and-replace functions can be carried out to replace every tktk in the project and have a fully customized and standardized application within minutes.

In VS Code conduct a workspace wide search and replace (you can access this using `Command`+`Shift`+`H` in macOS or `Ctrl`+`Shift`+`H` on Windows) in this *exact* order:

**It is *extremely important* to ensure Match Case is *on* and that Match Whole Word is *off* when doing these searches! Not following this instruction will result in a broken app.**

1. Search for tktks. Replace these with a plural-all-lowercase word. For example: ducks.
2. Search for tktk. Replace these with a singular-all-lowercase word. For example: duck.
3. Search for Tktk. Replace these with a singular word starting with an uppercase letter. For example: Duck
4. Change your filenames in a the same fashion. 
5. Done!

Why tktk? It's journalism lingo for something that needs to be replaced before going to publication. It isn't an acronym for anything and since it doesn't occur in English words it's easy to search for in a document and replace - exactly its intended use here.