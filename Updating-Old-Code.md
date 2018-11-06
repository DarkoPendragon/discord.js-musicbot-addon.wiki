# discord.js-musicbot-addon v11 And Up Examples
***
Version 11 brings a major new feature to the music bot. Better export handling!  
You can now access the data from the music bot after set the options and starting it. Version 11 also changes how the bot is started/called. Follow as below:  
```js
const Discord = require('discord.js');
const Music = require('discord.js-musicbot-addon');
const client = new Discord.Client();

Music.start(client, {
  youtubeKey: "some-key_here"
});

client.login("discord_AppToKEn");
```  
  
With this, you can now view/edit data with the music bot. For example:
```js
const Music = require('discord.js-musicbot-addon');
console.log(Music);

// Will produce: { start: [Function] }
// However, once started, the data will change.

Music.start(client, {
  youtubeKey: " "
});

console.log(Music);

// Will now have the start, and a new 'bot' section.
// This section contains the rest of the data, such as commands.

console.log(Music.bot.commands); // Will log the commands.
console.log(Music.bot.commands.get("<command name>"); // Will get the desired command, as you set the name.

// Lets say you changed the 'play' command to 'wallrus' for some reason.
console.log(Music.bot.commands.get('walrus');
```
  
This way will only work in the space that `Music` is referenced. You can append (once stared) the data to the client as such:
```js
<client>.music = Music;
```
Replace `<client>` with whatever you have your client named. Whenever you reference/export the client from now on, you will have the Music data present as well.  
Using a class, as many bot creators do, is also a good way to do this. Here's a following example:
```js
const Discord = require('discord.js')

class Bot extends Discord.Client {
  constructor(options) {
    super(options);
    this.music = require('discord.js-musicbot-addon');
  }
}

const client = new Bot();

client.music.start(client, {<options>});
```