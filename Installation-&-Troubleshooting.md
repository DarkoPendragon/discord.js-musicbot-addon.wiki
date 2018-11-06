# Installation & Troubleshooting
***
# Installation
If this does not solve your problem feel free to drop by [the discord server](https://discord.gg/FKYrX4X).  
__In Command Line:__  
1. `npm i discord.js`  
2. `npm i node-opus`  or  `npm i opusscript`
3. `npm i discord.js-musicbot-addon`  
  
__Requirments:__
1. `ffmpeg` installed from [ffmpeg.org](http://ffmpeg.org) and exported to PATH.
2. [Node.js](https://nodejs.org/) version 8.0.0 or higher.
  
__Input Code:__
```js
const Discord = require('discord.js');
const Music = require('discord.js-musicbot-addon');
const client = new Discord.Client();

Music.start(client, {
  youtubeKey: "some-key_here"
});

client.login("TOKEN");
```
  
# Troubleshooting/Issues
***
__Common issues:__  
__Issue:__ FFMPEG was not found on your system.  
__Fix:__ Make sure ffmpeg is installed correctly and set in your PATH variable.  

__Issue:__ Couldn't find an Opus engine.  
__Fix:__ `npm install node-opus` or `npm install opusscript`  

__Issue:__ [NPM] ERR Cannot read property '0' of undefined  
__Fix:__ `npm i -g npm@4.6.1` or another lower version of npm.  

__Issue:__ TypeError: Invalid non-string/buffer chunk  
__Fix:__ Make sure you: A) Are using the latest version, B) Are using [ffmpeg](http://ffmpeg.org), C) Have Python 2.7.x installed, D) Have `ytdl-core` to the latest version.

__Issue:__ Any node-gyp errors. (build fail, missing cl.exe, etc.)  
__Fix:__ This one is a little more complicated.  
1. Download and install [Visual Studio 2015](https://www.visualstudio.com/downloads/)  
2. New project -> Visual C++  
3. Install Visual C++  

If that doesn't fix your issue;  
1. Download and install the [Windows 8.1 SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-8-1-sdk)  

__Issue:__ `ffluent-ffmpeg` errors.
1. Download and install [ffmpeg](http://ffmpeg.org) correctly for your OS/env.
2. Export/Import/Set ffmpeg to your PATH.  
