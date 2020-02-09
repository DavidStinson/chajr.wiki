Below are the default templates used by chajr when creating files. These plain text files are made to be user-editable so make your own edits to them, and customize them to suit your needs. When a change is made to one of these template files, all newly created files of that type will follow the new template when chajr is run.

Unless the homebrew install location has been modified, the template files files can be found inside the  `/usr/local/etc/chajr/` directory. Check out the [Troubleshooting page](https://github.com/DavidStinson/chajr/wiki/Troubleshooting) if you can't find them there.

The contents of these files will persist across updates, so even if chajr changes, your templates will always stay the same and be usable across versions!

## Default Templates

### htmlTemplate.txt

The text in this file is copied into index.html inside the new directory when chajr runs.

    <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="UTF-8">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <meta http-equiv="X-UA-Compatible" content="ie=edge">
      <link rel="stylesheet" href="css/main.css"/>
      <script defer src="js/main.js"></script>
      <title>Title</title>
    </head>
    <body>
      
    </body>
    </html>

### cssTemplate.txt

The text in this file is copied into css/main.css inside the new directory when chajr runs.

    

### jsTemplate.txt

The text in this file is copied into js/main.js inside the new directory when chajr runs.

    /*-------------------------------- Constants --------------------------------*/  
    
    
    
    /*-------------------------------- Variables --------------------------------*/
    
    
    
    /*--------------------------------- Objects ---------------------------------*/
    
    
    
    /*---------------------------------- Cache ----------------------------------*/
    
    
    
    /*----------------------------- Event Listeners -----------------------------*/
    
    
    
    /*-------------------------------- Functions --------------------------------*/
    
    

### readmeTemplate.txt

The text in this file is copied into README.md inside the new directory when chajr runs.

    

Note the chajr script also places the title of the project as a header and the current date as a sub-head into your readme page. This happens independently of the readmeTemplate.txt file. While this behavior can be changed, it requires modifying the script, and therefore will not persist across updates.