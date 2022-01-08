# Creating Examples and Tutorials

At the moment, netnet's "Internet Artists' Guide" (the learning guide) has a section for **examples**, another for **tutorials** and then an **appendix** with links to various netnet reference widgets. This wiki explains how to use netnet's built-in meta-widgets to create interactive code examples as well as hypermedia tutorials. Creating new reference widgets for addition to the appendix is a bit more of an involved process (no meta-widget for this, you'll need to write some code), see [Creating Widgets](Creating-Widgets) for more on that.

## Creating Interactive Code Examples

#### a simple code sketch

The quickest way to start working on an interactive code example is to go straight to netnet's editor: https://netnet.studio/#sketch and start writing (or copy+paste) some code. Once you've created something you want to share with a student or collaborator use the save shortcut (`ctrl + s` or `cmd + s` on Mac). Using this shortcuts saves the code currently in the editor into netnet's local session data (see [Data Privacy](Data-Privacy) for more on that), but netnet will also give you the option to "share" this sektch, choose the "Can I share it" option and netnet will present you with a sharable URL that you can copy+paste anywhere. This URL contains a compressed version of the code itself, this way examples/sketches can be shared with others without the need to create accounts or store any data on our servers. Sharing sketches with students and collaborators via netnet is great because not only can they inspect your code using netnet's friendly helper info (by double-clicking on any piece of your code) but also experiment with it in realtime. Any remix they make can then be sent back to you the same way!

#### annotated code sketches

You can also create annotated code examples, using the **Demo/Example Maker** widget, where netnet is used to explain the code in its editor step by step. Here's [a simple example](https://netnet.studio/#example/eJx1Um1P2zAQ/is3T+JFyihjmsZKV6mwamvHKqa0TFPDB9e5NqaOncWXhYD47zu3dAXBJEuW7cfPy93dCStzFG2RYu5EJKgpwunr+Pt56yyOYSa9Vp4fltiI9vvjSCiXBsTrsLdw2NzGkw+jb4dL8tUonlycDm6VHV7W1xfnx8Vw8uP6Ytw3l2f9j6NJFTeHv/B3r9dbHvaOkEm1nTvRnt4J0mQC6wKJtF2AJ1kSpgyZO1V50baVMewObyi4wxJ3PUj4g2UDXueFQcAbudrJQchiPZWSEDJXwwCUtDBDqDymAYA3hZHawh5l2i5BWuuIwfsQQgE/5A1gqsmVr8R9tLUXygJ9gzla8ltz07fRu6t/7saZ9sCLJTee3DycVr9x/TsCCjBnQxAljQnGMoTOrKv4GctOa9bdgqVNweglQu48ba59BJrYsvXak38QcQXaUMFOiNLdMXSy5ttZ0EmntbpcsSnj/FNc6zmQ5MIfPK/AmWOgpUcFONrGP0WqEe0qzcbMY8HA+UJBoEbgpiguP3FJEp6zlUgiIqgzrbJND4MMuBIcC5RPKF6yGlNZKapK/M8oDey6EbVsIuj4gjWUkd5/SoTh0UgEt0gZrZZ88XPw+Ut/HE93M8rNmxLnPIZW4e7VQci5t5+IbtBk90VVFs5jpxUIu2EYeOgS4TdmmDaU5yHipnOWFRFSdrluOodMRI0zKOSCv3C6q/u/GGI/Hw==) of what an annotated code demo look like.

![demo/example maker widget](example-maker.png)

To create these start by opening the **Demo/Example Maker** widget with the `ctrl + 4` (`cmd + 4` on Mac) shortcut key. You can use this to create step-by-step instructions which will appear like a "table of contents" in netnet's **Code Examples** widget that'll automatically open along with the code in the editor when you share the generated URL with others.

You need at least 1 step  which is named "getting started" by default, but you can change this by editing the content in the *step title* field and pressing the *update step* button. You can optionally choose to have netnet focus on (spotlight) a particular section of your code by specifying the line nubmers (comma separated) of the code you'd like to highlight in the *line numbers* field. The text you type into the *explain step* field is the content that will show up in netnet's speech bubble.  This can include HTML code (like `<code>`, `<b>`, `<i>` and `<a>` elements). To save the contents of a step press the *update step* button.

To add a new step to your demo press the *add step* button. You can switch between and edit other previously created steps by selecting it in the *editing step* drop down menu, making any edits, and then pressing *update step*. You can also optionally delete the currently selected step from the list by pressing the *remove step* (warning, there is no "undo").

To share your annotated code example with someone simply press the **generate link** button and then click on the generated link (containing not only your compressed code but also all the annotation data) to copy it.

#### contributing your annotated sketch as a new netnet demo

 If you'd like to contribute the example you made to our project so that it appears in netnet's **Code Examples** widget publicly for everyone to learn from, you'll need fork the [netnet.stuio repo](https://github.com/netizenorg/netnet.studio) and clone down a local copy to your own computer. Then you can use the **Demo/Example Maker** widget to give your demo a **name** as well as select which category of demo it falls under from the drop-down menu. Then click on **download json** to download the example data you've created. Place that file into the `/netnet.studio/data/examples/` folder. Once there, *commit* this change and *push* your updates to GitHub. Then create a [pull request](https://github.com/netizenorg/netnet.studio/pulls) so we can review it before including your contribution to the project!

## Creating Interactive Hypermedia Tutorials

**WARNING: THIS PART IS STILL WORK IN PROGRESS**

In netnet v1.0, creating a new interactive hypermedia tutorial involved writing a lot of code. But I've been working on some tools for being able to generate all the necessary metadata using widgets/tools built right into netnet! You can check these out by opening up https://netnet.studio/ and pressing:
- `ctrl + 3` (or `cmd + 3` on Mac) to open the **Netitor KeyLogger** widget, which can be used to record whatever you type into the code editor (which can later be played back in the interactive tutorials)
- `ctrl + 2` (or `cmd + 2` on Mac) to open the **Live Streeeeeeeamz** widget, which is used to record the video (talking head) for tutorials as well as optionally also record whatever you type (like the KeyLogger) while recording that video so that your code/typing can be played back in sync with the recorded video.
- `ctrl + 1` (or `cmd + 1` on Mac) to open the **Tutorial Maker** widget, which is used to create a new tutorial from videos and keylog data generated with the previous widgets. This widget is used to create the tutorial's metadata as well as add keyframes for any pop-up widgets and/or code highlights during the tutorial.

This system is still very very rough around the edges, it can only really be used locally (see [Setting up a local environment](Setting-Up-The-Repo-Locally)), but if you're curious to give it a try you can check out our internal [tutorial for making tutorials](https://www.youtube.com/watch?v=Ik927WIslYw).
