
https://github.com/netizenorg/netnet.studio/wiki/editor.mp4

![editor features](editor.mp4)

[editor features](editor.mp4)

<video src="editor.mp4"></video>

<video src="https://github.com/netizenorg/netnet.studio/wiki/editor.mp4"></video>

[netnet.studio](https://netnet.studio) is both a place for learning (via interactive tutorials) and making (via it's beginner friendly code editor). This page covers netnet's code editor and most of it's related features/functionality. To get started sketching code in netnet all you need to do is visit [https://netnet.studio](https://netnet.studio), introduce yourself to netnet and then let it know that you want to sketch (rather than learn). Alternatively, [https://netnet.studio#sketch](https://netnet.studio#sketch) is an even quicker way to go straight to a new blank sketch.

- [Standard Code Editor Features](#standard-code-editor-features)
- [Special Code Editor Features](#special-code-editor-features)
  - [realtime editing](#realtime-editing)
  - [friendly error messages](#friendly-error-messages)
  - [built in references](#built-in-references)
  - [tidy code](#tidy-code)
- [Saving/Sharing Your Work](#savingsharing-your-work)
  - [sketches](#sketches)
  - [projects (GitHub integration)](#projects-github-integration)


# Standard Code Editor Features

![basic editor features](standard-features.gif)

netnet's editor was modeled on popular modern code editors like [Sublime](https://www.sublimetext.com/), [Atom](https://atom.io/) and [VSCode](https://code.visualstudio.com/), and so it includes all the basic functionality you'd find in these editors, but our goal is not to reinvent the wheel. netnet is more like "training wheels", it was designed to help artists and creatives get started learning to code for the WWWeb, but our goal is to eventually help you grow into using professional developer tools when you're ready. To that end, the following features are those you'd find in standard code editors, so that as you get used to using them in netnet, they should feel familiar when graduating to a more professional editor:

- **line numbers**: Technically you can write code in any plain old text editor, code is just text after all, but code editors include features that make the process of writing code a little less painful than it would be in a basic text editor. One simple, but very important way they do this is by including line numbers. Standard developer tools often include systems for reporting error messages when you make a mistake in your code. These messages will often point to the line number the developer tools *believe* this error might be occurring. Though it's not correct 100% of the time, the issue is usually somewhere around the reported line number, this means rather than having to review your entire file for a potential bug, you can focus on the specific area your error message points you to.

- **syntax highlighting**: Another way code editors make writing code less painful than it would be in a plain text editor is by adding colors to different parts of our code, this colorizing is referred to as "syntax highlighting". This makes code easier to read and write because we can more easily visually parse out the individual pieces of our code. Furthermore, when you get used to the color scheme, syntax highlighting also helps prevent bugs, because when you notice the colors are off it's usually a good indicator that you might be missing a piece of syntax in your code. By default netnet has a "dark" syntax highlighting theme set, but you can change this in its *editor settings* which can be found in the **Functions Menu** (accessible by clicking on netnet's face)

- **code hinting**: Most modern code editors include a form of code auto-complete known as "code hinting". As you type code in the editor you should see a drop down menu appear with auto complete suggestions. Selecting an item from the list, by using your mouse or your arrow keys and then clicking *Tab* or *Enter*, will automatically paste the snippet of code you chose from the list. Getting used to using code hints not only makes it faster to write code, but also helps you avoid making syntax errors.

- **shortcut keys**: It takes some practice to memorize and get used to using shortcut keys, but when you do, not only do you write code a lot quicker, it also helps you stay focused on what you're writing and less on trying to find functionality in menus. For this reason we've included (as much as we can) all the standard shortcut keys like CMD+C and CMD+V to copy and paste, CMD+S to save your progress, CMD+A to select-all and even CMD+D to select multiple instances of the same text with multiple cursors (one of our favorite features in modern code editors) among others. **NOTE**: "CMD" is the shortcut key in Mac, but of course all the same shortcut keys exist on Windows and Linux by substituting it for the "CTRL" key.

# Special Code Editor Features

In addition to the standard features listed above, netnet also has a few extra features aimed at making it easier for beginners and artists to experiment with code.

### realtime editing

![realtime editing](realtime-updates.gif)

When working on a web page, you typically create your HTML file and write your code using a code editor first, and then you open that same HTML file in a web browser in order to run (or "render") your code and view your work. In some cases (when writing JavaScript code or using JavaScript libraries that load external assets like sound or image files) you need to run a local development server in order to view your project in your browser, without one you will get [CORS errors](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS/Errors). Running local dev servers is pretty standard practice in professional web development but it can be a frustrating hurdle for beginners.

One of the many reasons we chose to make netnet a web-based code editor is to get around having to setup all these extra steps! Because netnet is already hosted online (and because we've written a bit of fancy backend code on our server), there's no need for a development server and because the editor exists on the same page as your output you see the rendered results of your code as soon as you type it (or technically half a second later). We believe that being able to see the changes of your code immediately is key to experimentation. The standard flow of: making a change in your editor > saving that change > switching over to your browser > and refreshing your page to see the results; can often break your cognitive flow when experimenting with code. Seeing changes as you type also lends itself to interesting discoveries you might otherwise have missed.

That said, realtime coding environments can sometimes get a little buggy. For this reason you can also change the default **realtime rendering** behavior by setting *autoUpdate()* to *false* in the *editor settings* of the **Functions Menu**. (accessible by clicking on netnet's face)

You can also change netnet's default layout in the *editor settings* of the **Functions Menu** by choosing a different option in the *changeLayout()* function. While code editors and browsers are typically two separate apps, most developers will use their browser's built-in developer tools to check for error messages, in the browser's JavaScript "Console", as well as experiment with minor tweaks in the browser's "Inspector". netnet's layout options are modeled on standard layout options found in most web browser's developer tools.

### friendly error messages

![friendly errors](friendly-errors-1.gif)

Errors and bugs are a pretty standard part of the coding process and so various different tools exist for different programming languages to help identify where and what the issue might be so that you can more efficiently debug your code. Most of these tools display error messages using coding lingo which can be alienating for beginners. Even more frustrating is the fact that bugs in HTML and CSS (unlike JavaScript) don't typically return error messages at all (which is something we discuss in a couple of our tutorials).

For this reason we've created a friendly error system for translating common errors into more beginner friendly language, not just for JavaScript errors but for HTML and CSS as well! When netnet notices a mistake in your code it will mark the line the mistake appears on with a red or orange dot, whether it's a technical error or not (sometimes the browser can fix your mistakes, but we don't want you to develop bad practices, so we point these out too!). When you click on that dot netnet will explain what the mistake it *thinks* you made in plain English (more or less). Like all error spotting tools, netnet will always know when you made a mistake, but it might not be 100% correct on exactly where or what that mistake is.

![friendly errors](friendly-errors-2.gif)

When explaining a potential bug in your code, netnet will also give you the option to launch the **Code Review** widget (which can also be found in the *my sketch* or *my proejct* section of the **Functions Menu**), this widget looks a lot more like something you'd find in professional developer tools, it displays all your errors in the same list written in programmer lingo. As we mentioned before, netnet isn't here to *replace* standard tools, it's here to help you get started. For this reason we think it's helpful to use this Code Review widget to start getting accustomed to the way these errors might normally look in standard tools. But don't worry, netnet can still translate these errors into friendlier langauge for you by clicking the line number links that appear above each of the error messages in the Code Review widget.

### built in references

![references](built-in-refs.gif)

When it comes to code, nothing is every *really* created from "scratch", we all regularly copy+paste code. Most developers depend on various libraries and frameworks to produce their work, which were written using APIs and languages created by others, which themselves where written in other languages and dependent on other APIs, etc. In addition to using libraries, today it's common practice for web developers to constantly reference sites like the [Mozilla Developer Docs](https://developer.mozilla.org/en-US/) and forums like [stackoverflow](https://stackoverflow.com/) to answer questions and copy snippets of code.

But copy+pasting is an art, if you don't know what your copying and where to put it, even coming across the perfect piece of code online isn't going to do you any good. For this reason we built netnet to be well versed in modern HTML, CSS and JavaScript so that if you're ever looking at code in the editor you don't understand, you only need to double click that piece of code and netnet will explain it to you. If netnet's explanation isn't satisfactory you can ask it for more info which will launch one of our **Reference Widgets**, which contains educational information on the various HTML/CSS/JavaScript elements, properties, methods, etc, scraped from the most reputable online resources with extra info/updates/edits written by us. And when that's not enough information for you, our widgets will often link out to other online resources so you can dive even deeper.

### tidy code

![tidy code](tidy.gif)

It's not the most radical feature, but inside the *my sketch*|*my project* section of the **Functions Menu** you'll also find the option to *tidyCode()*. Like syntax highlighting and line numbers, clean and proper code indentation is key to avoiding common mistakes. Seasoned developers know this, but it can be tricky for beginners to keep their code indented properly when they're first getting started. So when things get messy, you can always ask netnet to clean it up for you.

# Saving/Sharing Your Work

Although netnet.studio is primarily a space for learning and experimenting, there are numerous different ways to use it to save and share your sketches as well as even create and publish multi-file projects onto the Web thanks to our GitHub integration.

### sketches

![sharing work](share-sketch.gif)

In netnet parlance, a "sketch" is a piece of Internet art consisting of only a single HTML file. Of course, this does not mean that sketches can *only* be written in HTML. Because HTML is a "polyglot" language, you can also use `<style>` and `<script>` elements to import and/or write CSS and JavaScript code directly into the same HTML file (not to mention other languages like SVG, MathML, GLSL, etc).

There are a few of different ways to "save" and "share" a sketch:
- In the *my sketch* section of the **Functions Menu** you'll also find the option to *saveSketch()* which stores the current state of the sketch locally in your browser so that netnet can "remember" where you left off the next time you return to the site. You can also find that function using the search bar or use the shortcut key CMD+S (on Mac) or CTRL+S (on Windows and Linux).
- You can click *downloadCode()* in the *my sketch* section of the **Functions Menu** in order to download a copy of your sketch as an HTML file to save locally on your computer. Inversely, you can click *uploadCode()* to open a locally saved HTML file in netnet's editor (like everything in netnet, both of these functions can be found using netnet's **Search Bar**)
- To share a netnet sketch directly in the studio you can click *shareSketch()* in the *my sketch* section of the **Functions Menu** (or find it in the **Search Bar**) to ask netnet to generate a URL (link) for your sketch as it appears in that moment. We don't save anything you do on netnet on our servers by default (see the [Data Privacy](Data-Privacy) section)

### projects (GitHub integration)

In netnet parlance a "project" is essentially a [repository](https://en.wikipedia.org/wiki/Repository_(version_control)), a piece of Internet art being [versioned](https://en.wikipedia.org/wiki/Software_versioning) on GitHub. Any seasoned web developer will tell you that it's important to version your code, and if you plan to work collaboratively (especially on open source projects) it's best to get your code up on GitHub. Of course there are other sites for sharing/hosting open source code repos, but there's no question that GitHub has become the most popular. A GitHub profile is a modern creative technologist's "portfolio" of sorts. GitHub, versioning and other related concepts are not exactly the easiest things for beginners to get a handle on, but in the interest of slowly easing you into the world of pro Internet art, we felt rather than saving projects on our own server and locking you into our system, we'd instead help get you started on your path towards becoming a respectable creative developer and slowly start building out your creative portfolio from netnet.

Besides [creating an account](https://github.com/join) on GitHub, you won't actually need to use git or GitHub directly, netnet will walk you through the process and take care of all the versioning steps behind the scenes. Assuming you have a GitHub account, you can connect netnet to your account by clicking **login** at the top of the **Functions Menu**.  This will redirect you to a GitHub authentication page before returning you back to netnet, now connected to your GitHub.

![GitHub Authentication](gh-integration.gif)

Once authenticated the **login** button in the **Functions Menu** becomes a **logout** button, and the *my sketch* section becomes *my project*. There you'll still find the *codeReview()* and *tidyCode()* options like before, but you'll also find a few new options:
- **uploadAssets()** will launch the **Project Files** widget, this lets you upload images, sound and video files and any other assets you'd like to include in your project to embed in your HTML page. netnet takes care of uploading these files to your GitHub repo for you.
- **newProject()**, unlike the *newSketch()* option which merely clears the current data in the editor to start with a new blank canvas, when you click *newProject()* netnet will walk you through creating a new repository on GitHub and handle all the versioning stuff behind the scenes.
- **openProject()** can be used to open any project you've got saved on your GitHub account, whether or not it was initially created on netnet, assuming it's a web project (which means it must have an "index.html" file saved in the root directory)
- **saveProject()** will not only backup your progress to GitHub, but it will do so by creating a new "[commit](https://stackoverflow.com/questions/43970559/what-is-exactly-meaning-of-commit-command-in-git)" for you (that's more versioning lingo you don't need to worry about yet). When working on a project you can also use the CMD+S (or CTRL+S) shortcut key to save/commit your changes.
- **publishProject()**, another reason for our decision to integrate GitHub into netnet was to take advantage of the free web hosting provided by GHPages. Getting works published on the Web can be another difficult hurdle for beginners. Traditionally you needed to create a paid account with a hosting provider, then you needed to download an FTP client and get that connected to your host, and there was plenty that can go wrong in that process. Even using a free service like GHPages can be intimidating for beginners (check out Mozilla's reference page "[How do I use GitHub Pages?](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Using_Github_pages)"). But on netnet all you need to do is click *publishProject()* and netnet takes care of the rest! (we'll save "how to roll out your own web server from home" for a more advanced set of tutorials, but if you're curious, you should check out the [https://homebrewserver.club/](https://homebrewserver.club/))
- **shareProject()**, even though you've got the option to publish a project on the web using GHPages, netnet can still create sharable links to your projects inside netnet.studio just like it does when you're working on sketches. This has the benefit of displaying your code alongside the output, should you want to share that with someone, as well as makes it easy for other artists to **remix** your project. To "remix" a project on netnet means that it will create a "[fork](https://en.wikipedia.org/wiki/Fork_(software_development))" (more versinoing lingo) of that project on GitHub for you automatically.
