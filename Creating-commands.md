## Commands

To create a command, you must first go to modules/chat.js and add the command to the commands array, we use this to avoid malicious codes.  
`const commands = ["item","api","info","yournewcommand"];`  

After that, you need to create a .js file in the commands dir, it needs to have the same name as the one that you put in the array.

This is the basic command structure:

```js
const Discord = require("discord.js");
var waky = {};

waky.run = function(command, client, message, server, sync) {
    //code
}
module.exports = waky;
```

That's a basic structure created to make it more simple, it's a funcion with args that we get from chat.js when a member use a command, you don't need to use all of them, and maybe they will still get some changes.

+ command: Array with the member input, something like ["prefix","command","something","else"]  
+ client: The bot client  
+ message: See: https://discord.js.org/#/docs/main/stable/class/Message  
+ server: Current server json object, you can change/get values from that, so we don't do a mysql query every time that a user issue a command just to get the prefix. Same values as the mysql one.  
Example: `server.divinepride = command[3];`  This command changes the divinepride api.  
Then we can call mysql to store, but to get it, we use the table.  
+ sync: Same as before, but with the table sync.  