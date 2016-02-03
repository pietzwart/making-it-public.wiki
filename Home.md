#### Welcome to the making-it-public wiki!

Ok; don't freak out, but github also provides a wiki system. The idea is that the repositories could stand alone, and it's like, a different type of content than READMEs or source code. It's appropriate to describe technical processes and the reasons behind the ways of doing in this wiki section, because the alternative is explaining this in mails, which would be a nightmare. So, here is the beef:

## How we generate an epub from HTML files 

So, an epub is just a zipped folder. Instead of it being named `book.zip`, it's just an extension called epub: `book.epub`. It's quite simple. But to make a complete epub, with a table of content, a stylesheet, encapsulated media (or not) we use [pandoc](http://pandoc.org/). Pandoc is a command line tool. André wrote an big recap on it's usage here: https://pzwiki.wdka.nl/mediadesign/User:Castrobot/Hybrid-Publishing . Bottom line; it works well, but the actual command you need to enter is very long. The better the epub, the more the arguments, so the longer the command.

Max came up with the idea to call this super long command in a script, making it easier to actually generate the epub from scratch. In the current structure (as I am writing) you will find this script at `book/generatebook.sh` .

You must run the script within the `book/` folder because the script expects the files it needs to make the epub to be at the same working directory level as the script.

So when you make changes to the HTML for example and then want to see you changes in epub situ, just move to the folder with your terminal, and run

```
sh generatebook.sh
```

if it runs successfully, you'll see your prompt return to it's waiting stage, signifying that the script ran properly, and ashes.epub will be up to date.

If it fails, you'll get an error message right there and then in your terminal session, explaining what is missing, or what went wrong. But it's unlightly!

Voilà!