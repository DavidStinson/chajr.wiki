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

    body {
      font-family: sans-serif;
    }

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

# Node/Express/MongoDB Templates

### node/bin/wwwTemplate.txt

    /**
     * Module dependencies.
     */
    
    const app = require('../server');
    const debug = require('debug')('test:server');
    const http = require('http');
    
    /**
     * Get port from environment and store in Express.
     */
    
    const port = normalizePort(process.env.PORT || '3000');
    app.set('port', port);
    
    /**
     * Create HTTP server.
     */
    
    const server = http.createServer(app);
    
    /**
     * Listen on provided port, on all network interfaces.
     */
    
    server.listen(port);
    server.on('error', onError);
    server.on('listening', onListening);
    
    /**
     * Normalize a port into a number, string, or false.
     */
    
    function normalizePort(val) {
      const port = parseInt(val, 10);
    
      if (isNaN(port)) {
        // named pipe
        return val;
      }
    
      if (port >= 0) {
        // port number
        return port;
      }
      return false;
    }
    
    /**
     * Event listener for HTTP server "error" event.
     */
    
    function onError(error) {
      if (error.syscall !== 'listen') {
        throw error;
      }
    
      const bind = typeof port === 'string'
        ? 'Pipe ' + port
        : 'Port ' + port;
    
      // handle specific listen errors with friendly messages
      switch (error.code) {
        case 'EACCES':
          console.error(bind + ' requires elevated privileges');
          process.exit(1);
          break;
        case 'EADDRINUSE':
          console.error(bind + ' is already in use');
          process.exit(1);
          break;
        default:
          throw error;
      }
    }
    
    /**
     * Event listener for HTTP server "listening" event.
     */
    
    function onListening() {
      const addr = server.address();
      const bind = typeof addr === 'string'
        ? 'pipe ' + addr
        : 'port ' + addr.port;
      debug('Listening on ' + bind);
    }

### node/envTemplate.txt

    PORT=3000

### node/serverTemplate.txt

    const createError = require("http-errors");
    const express = require("express");
    const path = require("path");
    const cookieParser = require("cookie-parser");
    const logger = require("morgan");
    
    require('dotenv').config();

    const indexRouter = require("./routes/index");
    const tktksRouter = require("./routes/tktks");
    const usersRouter = require('./routes/users');
    
    require("./config/database");
    
    const app = express();
    
    // view engine setup
    app.set("views", path.join(__dirname, "views"));
    app.set("view engine", "ejs");
    
    app.use(logger("dev"));
    app.use(express.json());
    app.use(express.urlencoded({ extended: false }));
    app.use(cookieParser());
    app.use(express.static(path.join(__dirname, "public")));
    
    app.use("/", indexRouter);
    app.use("/tktks", tktksRouter);
    app.use('/users', usersRouter);
    
    // catch 404 and forward to error handler
    app.use(function(req, res, next) {
      next(createError(404));
    });
    
    // error handler
    app.use(function(err, req, res, next) {
      // set locals, only providing error in development
      res.locals.message = err.message;
      res.locals.error = req.app.get("env") === "development" ? err : {};
    
      // render the error page
      res.status(err.status || 500);
      res.render("error");
    });
    
    module.exports = app;

### node/config/dbTemplate.txt

    const mongoose = require('mongoose');
    
    mongoose.connect('mongodb://localhost/tktks', {
      useNewUrlParser: true, 
      useCreateIndex: true, 
      useUnifiedTopology: true
    });

### node/controllers/controllersTemplate.txt

    const Tktk = require("../models/tktk");
    
    module.exports = {
      index
    };
    
    function index(req, res) {
      Tktk.find({}, function(err, tktks) {
        if (err) return next(err);
        res.render("tktks/index", { tktks });
      });
    }

### node/models/modelTemplate.txt

    const mongoose = require("mongoose");
    const Schema = mongoose.Schema;
    
    const tktkSchema = new Schema({
    
    });
    
    module.exports = mongoose.model("Tktk", tktkSchema);

### node/routes/tktksTemplate.txt

    const express = require("express");
    const router = express.Router();
    const tktksCtrl = require("../controllers/tktks");
    
    router.get("/", tktksCtrl.index);
    
    module.exports = router;

### node/routes/usersTemplate.txt

    const express = require("express");
    const router = express.Router();
    
    router.get('/', function(req, res, next) {
      res.send('A place for users');
    });
    
    module.exports = router;

### node/routes/indexTemplate.txt

    const express = require('express');
    const router = express.Router();
    
    router.get('/', function(req, res, next) {
      res.render('index', { title: 'Tktk Index' });
    });
    
    module.exports = router;

### node/views/tktks/indexTemplate.txt

    <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <link rel="stylesheet" href="/stylesheets/main.css" />
      <title>Tktks</title>
    </head>
    <body>
      
    </body>
    </html>

### node/views/indexTemplate.txt

    <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <link rel="stylesheet" href="/stylesheets/main.css" />
      <title><%= title %></title>
    </head>
    <body>
      <h1><%= title %></h1>
      <p>Welcome to <%= title %></p>    
    </body>
    </html>

### node/views/errorTemplate.txt

    <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <link rel="stylesheet" href="/stylesheets/main.css" />
      <title>!!ERROR!!</title>
    </head>
    <body>
      <h1><%= message %></h1>
      <h2><%= error.status %></h2>
      <pre><%= error.stack %></pre>
    </body>
    </html>

### node/packageJsonTemplate.txt

    {
      "name": "tktks",
      "main": "./bin/www",
      "version": "0.0.0",
      "private": true,
      "scripts": {
        "start": "node ./bin/www"
      },
      "dependencies": {
        "cookie-parser": "~1.4.4",
        "debug": "~4.1.1",
        "dotenv": "~8.2.0",
        "ejs": "~2.6.1",
        "express": "~4.16.1",
        "http-errors": "~1.6.3",
        "mongoose": "~5.9.2",
        "morgan": "~1.9.1"
      }
    }