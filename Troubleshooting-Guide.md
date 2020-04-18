## The Guide to Troubleshooting DBM, by a self-proclaimed genius...

***

### If in doubt, put quotes around it. (Check Variable)
Seriously, the amount of times people have come with two missing quotes in their **Check Variable** is _amazing_. If you want to put a variable in the comparison field however, input should go from `"blablaputtexthere"` to `` `${tempVars("text")}` ``.

***

### I've got an error, I don't know where it came from!
There are two ways to go about diagnosing and fixing this:
1. Put **Send Message to Console (Logs)** around all your actions, It'll stop after a certain log, the action directly after that is the guilty one. Now, refer to [quotes]()
2. Go to your logs, read the error, specifically the end of each line, it will be `bot.js` for a while, the action you should be looking at will be the first non-`bot.js`, now, check that action, refer to [quotes]() again.

***

### _undefined_
Oh no! Your variable is undefined! Check where you defined it, did you define it correctly with a valid search (For **Find** type actions)? Did you define it at all (Maybe you deleted the action)? Or maybe did you define it after the action where you wanted to use it?
If any of these are correct, fix it!

***

### TypeError: Cannot read property '____' of ____
If your second blank is `undefined`, you're in luck! Refer to [undefined]()
Otherwise, it might be `null`, refer to [undefined]() but keep in mind that actions will only return null if they can't define the variable, they've been asked to and they've tried, but they haven't succeeded.
If this is being used with **Loop Through List** or any **List** type actions.

***

### ENOENT; no such file or directory, open './---/---' (Read File)
**Read File** will emit this error when it can't find the file it's being asked to read, got to that directory and check that the file is there. Your file must have an extension, and can not be zipped (Make sure to include the extension in **Read File**). Also, **Read File** is unable to read files from URL, please use **Store HTML From Webpage** for that

***

### canvas.node is not a valid Win32 Application
Good question that is, there is currently no fix as far as I'm aware. If you believe that you have a fix, edit this Wiki and add the solution!

***

### 

***

## Music deserves its own category...

***

### Bot leaves/skips in the middle of playing music (Play File/URL/YouTube Video/YouTube Playlist)
Do `;grab WrexMusicFix` in [#bot-commands](https://discord.gg/DMDvzSe).

***

### Bot joins Voice Channel but immediately leaves