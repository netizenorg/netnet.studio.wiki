

If you noticed a spelling error or grammatical issue in one of netnet's speech bubbles and you want to help fix it, then you're in the right place! If you want a deeper dive into how these speech bubbles work refer to the netnet [Dialogue System](Dialogue-System) doc.

![dialogue-example.png](dialogue-example.png)

The process goes like this...

1. [if you haven't, first "fork" the repository](#fork)
2. [find the dialogue you want to edit](#find)
3. [edit the code for that dialogue](#edit)
4. [creating a "pull request" to contribute your edit](#pr)

# <a id="fork"></a> 1. "fork" the repository

If you haven't already created a "fork" of our repo, you'll need to do this first. Click on the Fork icon/button on the top-right hand corner of [netent's repo page](https://github.com/nbriz/netnet.studio), the fork icon/button should also be on the top-right corner of this page. This will create a linked copy (aka fork) of our repo onto your personal GitHub account. You can't edit our repo directly, but you will be able to edit your *fork* of our repo and later submit those edits via a "pull request" (more on that later).


# 2. <a id="find"></a> finding specific dialogue

The vast majority of netent's dialogue can be found in the project's [www/convos](https://github.com/netizenorg/netnet.studio/tree/main/www/convos) directory. There you'll find a list of directories named after their corresponding "widget" each with an `index.js` file containing the dialogue and related logic. Most of netnet's dialogue is associated with one widget or another, if the dialogue you want to edit was triggered while using the "student session" widget, for example, then that's where you'll find that text...

In the netnet screenshot above, the (?) icon next to "Last Save Point" in the student-session widget was clicked triggering a dialogue speech bubble. That text can be found in the [/www/convos/student-session/index.js](https://github.com/netizenorg/netnet.studio/blob/main/www/convos/student-session/index.js), specifically on [line 266](https://github.com/netizenorg/netnet.studio/blob/main/www/convos/student-session/index.js#L266).

![dialogue-search-example.gif](dialogue-search-example.gif)

That said, it's not always obvious which widget triggered the dialogue speech bubble, so if you ever get lost trying to find the text you're looking for, you can always use GitHub's repo [search bar](https://github.com/netizenorg/netnet.studio/search) to find the file that contains the line of dialogue you're trying to edit.

# 3. <a id="edit"></a> editing dialogue

Once you've forked the netnet.studio repo and you've found the file containing the text you want to edit (by either navigating the directory structure or using the **search bar** to find a specific piece of text) click on the pencil icon on the top-right of the file to start editing it. After that you might also want to enable "Soft Wrap" so you don't need to keep horizontally scrolling through the file to read longer lines of dialogue.

![dialogue-edit-example.gif](dialogue-edit-example.gif)

**NOTE** you will only see the edit/pencil icon if you are searching your fork of the repo, you will not be able to edit netizen.org's netent repo directly. At the time of this writing GitHub does not let you serach fork's, but you can use the search on our repo to find the file, then edit your version of that same file.

Once you've found the text you want to edit, like a misspelled word for example, simply edit that word and then scroll down to the bottom of the page to "Commit" the "change". Leave a brief comment explaining what you changed (if there's lots to explain about the edit you made, you can optionally fill in the "extended description" below that) then click the green "commit change" button so save your edit to your fork.


### a few considerations when editing dialogue

Lines of dialogue exist as [JavaScript strings](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), there are different ways to write JavaScript strings:
```js
'like this' // classic single quote string
"like this" // classic double quote string
`like this` // template literal strings
```

To keep things consistent (conforming to the [standard JS](https://standardjs.com/) style guide) we use single quotes to create strings, accept where we need to pass special variables into the strings, in which case we use template literal strings.

The dialogue that appears inside of netnet's speeach bubble will always be a string defined next to the `content: ` property of a dialogue object, whereas any text appearing in the pink response bubbles below the speech bubble will be defined inside the `options: ` object below it's corresponding *content* text.

When editing single quote strings it's important to remember to "escape" any apostrophes or single quotes, as those would unintentionally break the string, so for example: `'hey, what\'s up?'`  (notice the `\` before the apostrophe, that's how you "escape" characters in JavaScript strings, so that it's interpreted as an apostrophe character and not the JavaScript string syntax). When editing template literal strings you do not need to escape any apostrophes or single quotes because they can just be written normally without the escape character.

netent dialogue can also contain HTML, for example: `This would be a <b>bold</b> text, this would appear <i>italic</i> and this would be <a href="http://netizen.org" target="_blank">a link</a>`, when editing HTML make sure to be extra careful so you don't miss a closing tag or another piece of syntax. Keep this in mind while searching the repo for text you're trying to edit. In netnet's speeach bubble this text would just appear like: This would be a **bold** text, this would appear *italic* and this would be [a link](http://netizen.org); but if you search for "a bold text" it won't return any search results, because the actual code appears like `a <b>bold</b> text`.

If the text you're trying to edit is defined as a template literal string, instead of a single quote string, it means that somewhere in that string there is a variable being passed into it. A variable will look like `${this}`, so for example:
```js
    content: `Every time you press <b>${hotkey}+S</b> I'll save the current status of the studio: the current layout, any code we've written in my editor and any opened widgets along with their positions. This way if you leave and comeback we can pick up where you last left off.`,
```

This is what the code for the dialogue example shown in the netnet screenshot above looks like. the `${hotkey}` is a special variable that changes depending on the user's platform (CMD+S for mac, CTRL+S for Windows and Linux), it's also between HTML `<b>` tags so as to appear **bold**.

Be careful not to accidentally change or remove these variables when editing template literal strings (unless intended). That said, if you do happen to make a mistake it's not the end of the world, we'll catch it during "code review" and let you know how to fix it, so don't be afraid to edit anything!

# 4. <a id="pr"></a> creating a "pull request"

Once you've edited and committed a change to your forked repo it's now time to make that an official contribution to netnet.studio by opening up a "pull request"! A pull request or "PR" is how you let us know that you've made an edit you think we should include in our repo.

Navigate to the Pull Request (PR) tab on either [our repo's page](https://github.com/netizenorg/netnet.studio/pulls) or your forked repo's page. Click on the green "[New pull request](https://github.com/netizenorg/netnet.studio/compare)"

![new-pre-example.png](new-pre-example.png)

<!-- Alternately, GitHub may notice that your fork has an update that the original repo does not and may present you with a "Compare & pull request" button appearing at the top of your rep, if so you can alternately click that.

![compare-and-pull.png](compare-and-pull.png) -->

Make sure the request is going *from* the main branch of your form (the right side) *into* the main branch of the class repo (the left side). The arrow icon between the two conveys the direction of the pull request. *NOTE: If you don't see all the drop-down menus shown in the image below, you may first need to click on the "compare across forks" link.*

![pr-example.png](pr-example.png)

The PR should automatically name this new request after the commit message you left, but if not make sure to give the pull request a name/title that generally explains any/all of the edits you made.

Once the PR has been opened a page is created in the PR tab where a conversation about your contribution can take place. GitHub's PRs not only allow us to leave comments/feedback discussing your edits, but also enables us to reference specific lines of code from within the files you edited (like pull quotes). If we notice anything that needs addressing or changing before your contribution can be merged with our repo, we can start a "review" where we'll point out specific mistakes you might have made or changes we'd like you to consider.

If we do give you some feedback or request some changes, the PR will remain open and any future commits you make will automatically be registered in the PR page. Once everything looks good we'll "accept the pull request" which will "merge" your changes with our repo. Congrats you're now an official/credited contributor to netnet.studio forever a part of the repository's git history!

# next steps

If you want to learn even more about netnet's [Dialogue System](Dialogue-System) you can explore that doc.

If you want to make another contribution refer to our [contributors guide][contributors-guide.md] to learn how to dive even deeper into the repo!
