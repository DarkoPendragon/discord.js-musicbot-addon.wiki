# GitHub Wiki Documentation
## key documentation of discord.js-musicbot-addon
***
__The commands available are: (default names)__  
* `musichelp [command]`: Displays help text for commands by this addon, or help for a specific command.
* `play <url>|<search string>`: Play audio from YouTube.
* `skip [number]`: Skip a song or multi songs with skip [some number],
* `queue [index]`: Display the current queue or and item from the queue.
* `pause`: Pause music playback.
* `resume`: Resume music playback.
* `volume <number>`: Adjust the playback volume between 1 and 200.
* `leave`: Leaves the currently connected voice channel.
* `join`: Joins your currently connected channel.
* `clearqueue`: Clears the song queue.

__Permissions:__  
* If `anyoneCanSkip` is true, anyone can skip songs in the queue.
* If `anyoneCanAdjust` is true, anyone can adjust the volume.
* If `ownerOverMember` is true, the set ID of the user (`botOwner`) will over-ride CanAjust and CanSkip.  
* If `anyoneCanLeave` is true, anyone can make the bot leave the channel.
* If `anyoneCanJoin` is true, anyone can make the bot join a channel.  
  
# Functions Outside The Bot
***
As of v11, the bot now uses exports to pass data along _after_ the bot has been started. As of v12.0.3 there are now several "easy-exports" that allow you to change/do things outside of the bot, assuming you have the bots data saved somewhere (an example of how to do so would be `/examples/classBotExample.js`). Replace `Music` with the music object after it has been started. A quick example:
```js
const Discord = require('discord.js');
class Bot extends Discord.Client {
  constructor(options) {
    super(options);
    this.music = require('discord.js-musicbot-addon');
  }
}
const client = new Bot();

client.music.start(client, {
  youtubeKey: "APIKEY"
});

const failureNote = client.music.note("fail", "That thing you just did failed!"); // musicbot.note() function.
// failureNote will equal: ':no_entry_sign: | That thing you just did failed!'

// Change the YouTube key provided at Music.start()
client.music.changeKey("YouTubeApiKeyString").then((res) => {
  // Will resolve with the new <musicbot> object.
}).catch(console.error); // Errors if no key or the tyeof the key isn't a string.

client.login("TOKEN");
```  

## Music.changeKey([key]);
```js
@param {key}: String - key string to set.  
@returns {promise}: Object - The new musicbot object.
// Will change the given YouTube API Key from startup, and reset the searcher object with the new key.
```

## Music.verifyQueue([queueObject]);
```js
@param {queueObject}: Object - Queue to check for errors.  
@returns {promise}: String - Resolves "pass" if fine, rejects on error.
// Will verify data, but unlike in `checkQueues` it will not change/null the queue data.  
```

## Music.isQueueEmpty([queueObject]);
```js
@param {queueObject}: Object - Queue to check.  
@returns {promise}: String/Boolean - Resolves a true/false for empty/non empty queue, rejects when no queue is passed.
```

## Music.note([type], [text]);
```js
@param {type}: String - Type of note to pass.  
@param {text}: String - Text of note to pass.  
@returns {text}: String - Errors on invalid type, returns the message with type provided.  
// Valid types for the `note` function are: `wrap`, `note`, `fail`, `search`, `font`.
```  

## Music.addAdmin([admin]);
```js
@param {admin}: String - ID of the user to set.  
@returns {botAdmins}: Object - Rejects on invalid/no admin passed, resolves the botAdmins object.
// Remember that these aren't permanent.
```  

## Music.getQueue([server]);
```js
@param {server}: String - ID of the server to get.  
@returns {queue}: Object - Rejects the queue of the server, or null if there is none.
```  

## Music.setQueue([data]);
```js
@param {server}: Object/String - Queue data structure or ID of server to set.
@returns {promise}: Object - Rejects if an error occurred, will fill in missing data, resolves the queue once set.
// You can either supply a queue (see below) or a server ID to set a blank queue.
// Example of a queue data structure:
const data = {
  songs: [], // Array object for videos.
  last: null, // Last played song object.
  loop: "none", // Can be "none", "single", "queue".
  id: "serverID" // ID that the queue belongs to.
}
```  
  
# Options & Config.
***
Most options you can pass to the bot are competely optional and not needed. The only **needed** option is `youtubeKey`, the YouTube Data API key used for searches from YouTube. All options you can pass are below, listed with their data types, a breif description, and their defaults.  
Quick example (see more in `examples`):
```js
const Discord = require('discord.js');
const client = new Discord.Client();
const Music = require('discord.js-musicbot-addon');

Music.start(client, {
  youtubeKey: "APIKEY",
  prefix: ">/!??? ",
  leaveAlt: ["levi", "unicorns"],
  helpCmd: "help"
});

client.login("TOKEN");
```

## Basic Options.
| Option | Type | Description | Default |
| --- | --- | --- | --- |  
| youtubeKey | String | A YouTube Data API3 key. Required to run. | NaN |
| prefix | String | The prefix of the bot. | ! |
| thumbnailType | String | Type of thumbnails to use for videos on embeds. Can equal: `default`, `medium`, `high`. | default |
| global | Boolean | Use a global (all-in-one) queue over server specific ones. | false |
| maxQueueSize | Number | Max queue size allowed. | 20 |
| defVolume | Number | The default volume of music. 1 - 200. | 50 |
| anyoneCanSkip | Boolean | Allow anyone to skip. | false |
| anyoneCanPause | Boolean | Allow anyone to pause/resume. | false |
| clearInvoker | Boolean | Delete messages that invoke a command. | false |
| messageHelp | Boolean | Message the user on help command usage. If it can't, it will send it in the channel like normal. | false |
| botAdmins | Array | An array of Discord user ID's to be admins as the bot. They will ignore permissions for the bot, including the set command. | [] |

## Other Options.  
| Option | Type | Description | Default |
| --- | --- | --- | --- |  
| enableQueueStat | Boolean | Enable the "Playing/Paused" queue indicator. | false |
| anyoneCanAdjust | Boolean | Allow anyone to adjust volume. | false |
| ownerOverMember | Boolean | Whether the owner over-rides `CanAdjust` and `CanSkip`. | false |
| anyoneCanLeave | Boolean | Allow anyone to use the `leave` command. | false |
| botOwner | String | The ID of the Discord user to be seen as the owner. Required if using `ownerOverMember`. | NaN |
| logging | Boolean | Some extra none needed logging (such as caught errors that didn't crash the bot, etc). | false |
| enableAliveMessage | Boolean | Enables the bot to log a message in the console every x milliseconds. | false |
| aliveMessage | String | The message to be logged. \*_note_ | "Bot online since blah blah" |
| aliveMessageTime | Number | Time in _**milliseconds**_ the bot logs the message. | 600000 |
| requesterName | Boolean | Display the username of the song requester. | false |
| inlineEmbeds | Boolean | Whether or not to make embed fields inline (help command and some fields are excluded). | false |
| embedColor | [ColorResolvable](https://discord.js.org/#/docs/main/stable/typedef/ColorResolvable) | Color resolvable for embeds produced by the bot. | 'GREEN' |
| clearOnLeave | Boolean | Clear the queue on use of the leave command. | false |
| checkQueues | Boolean | If true, will periodically verify all queues every hour (from the latest `READY`). If something is wrong with a queue, the bot will nullify the queue and attempt to disconnect from voice connections from the server the queue belongs to. | false |  

## Command Options.  
| Option | Type | Description | Default |
| --- | --- | --- | --- |  
| helpCmd | String | Name of the help command. | help |
| disableHelp | Boolean | Disable the help command. | false |
| helpHelp | String | Help text of the help command. | Non-listed |
| helpAlt | Array | Alt names (aliases) for the help command. | [] |
| playCmd | String | Name of the play command. | play |
| disablePlay | Boolean | Disable the play command. | false |
| playHelp | String | Help text of the play command. | Non-listed |
| playAlt | Array | Alt names (aliases) for the play command. | [] |
| skipCmd | String | Name of the skip command. | skip |
| disableSkip | Boolean | Disable the skip command. | false |
| skipHelp | String | Help text of the skip command. | Non-listed |
| skipAlt | Array | Alt names (aliases) for the skip command. | [] |
| queueCmd | String | Name of the queue command. | queue |
| disableQueue | Boolean | Disable the queue command. | false |
| queueHelp | String | Help text of the queue command. | Non-listed |
| queueAlt | Array | Alt names (aliases) for the queue command. | [] |
| pauseCmd | String | Name of the pause command. | pause |
| disablePause | Boolean | Disable the pause command. | false |
| pauseHelp | String | Help text of the pause command. | Non-listed |
| pauseAlt | Array | Alt names (aliases) for the pause command. | [] |
| resumeCmd | String | Name of the resume command. | resume |
| disableResume | Boolean | Disable the resume command. | false |
| resumeHelp | String | Help text of the resume command. | Non-listed |
| resumeAlt | Array | Alt names (aliases) for the resume command. | [] |
| volumeCmd | String | Name of the volume command. | volume |
| disableVolume | Boolean | Disable the volume command. | false |
| volumeHelp | String | Help text of the volume command. | Non-listed |
| volumeAlt | Array | Alt names (aliases) for the volume command. | [] |
| leaveCmd | String | Name of the leave command. | leave |
| disableLeave | Boolean | Disable the leave command. | false |
| leaveHelp | String | Help text of the leave command. | Non-listed |
| leaveAlt | Array | Alt names (aliases) for the leave command. | [] |
| clearCmd | String | Name of the clear command. | clear |
| disableClear | Boolean | Disable the clear command. | false |
| clearHelp | String | Help text of the clear command. | Non-listed |
| clearAlt | Array | Alt names (aliases) for the clear command. | [] |
| setCmd | String | Name of the set command. | set |
| disableSet | Boolean | Disable the set command. | false |
| setHelp | String | Help text of the set command. | Non-listed |
| setAlt | Array | Alt names (aliases) for the set command. | [] |
| loopCmd | String | Name of the loop command. | loop |
| disableLoop | Boolean | Disable the loop command. | false |
| loopHelp | String | Help text of the loop command. | Non-listed |
| loopAlt | Array | Alt names (aliases) for the loop command. | [] |
| searchCmd | String | Name of the search command. | search |
| disableSearch | Boolean | Disable the search command. | false |
| searchHelp | String | Help text of the search command. | Non-listed |
| searchAlt | Array | Alt names (aliases) for the search command. | [] |  
| JoinCmd | String | Name of the join command. | search |
| disableJoin | Boolean | Disable the join command. | false |
| joinHelp | String | Help text of the join command. | Non-listed |
| joinAlt | Array | Alt names (aliases) for the join command. | [] |  