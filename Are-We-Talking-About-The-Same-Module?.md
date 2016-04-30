The word module is very overloaded in JavaScript.  If you're a node developer then we are probably talking about the same module.  If you're a front end developer we probably aren't on the same page.

We are on the same page if the modules you have in mind uses 

> module.extend = 

and if you use your module with 

> var myModule = require("myModule");

The modules I am referring to would look something like:

    var consoleMessage = function(){
        console.log("Message In The Console");
    };

    var alertMessage = function(){
        alert("Message In The Alert");  
    };

    var writeMessage = function(){
        document.write("<div>Message In The Write</div>");
    };

    var messenger = {};
    messenger.consoleMessage = consoleMessage;
    messenger.alertMessage = alertMessage;
    messenger.writeMessage = writeMessage;

    module.exports  = messenger;

Then this code is included and used like:

    var example = require("./module-example.js");
    example.consoleMessage();
    example.alertMessage();
    example.writeMessage();