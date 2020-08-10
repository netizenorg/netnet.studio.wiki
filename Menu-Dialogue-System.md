This page documents how to make use of netnet's menu/dialogue system. For general notes on how the menu/dialogue system works refer to it's section in the [Project Architecture](https://github.com/netizenorg/netnet.studio/wiki/Project-Architecture#NNM) wiki page. Additionally you can refer to the high-level documentation at the top of the [www/js/MenuManager.js](https://github.com/netizenorg/netnet.studio/blob/master/www/js/MenuManager.js) file itself.


# NNM.showTextBubble()

As explained in the [Project Architecture](https://github.com/netizenorg/netnet.studio/wiki/Project-Architecture#NNM) the two methods in charge of displaying and removing dialogue bubbles are `NNM.showTextBubble()` and `NNM.hideTextBubble()`, here are a few simple examples (again refer to the Project Architecture page for more detailed explanation on these):

```js
NNM.showTextBubble('hi')

NNM.showTextBubble('click <a href="http://me.com" target="_blank">me</a>')

const img = document.createElement('img')
img.src = 'images/menu/search.png'
img.style.width = '100px'
img.onclick = () => { alert('this is an image') }
NNM.showTextBubble(img)

// we can also highlight a particular line of text in the editor
// to draw attention to it when the bubble is open

NNM.showTextBubble({
  content: 'I like what you did here.',
  highlight: 5,
  highlightColor: 'rgba(0, 255, 0, 0.25)'
})

// if no highlightColor is specified, the default color is #E6DB6F69

// the examples above will all include the default "ok" option
// which, when clicked, will call `NNM.hideTextBubble()`
// but we can of course create our own options...

NNM.showTextBubble({
  content: 'do you like music?',
  options: {
    'of course!': () => {
      playMusic()
      NNM.hideTextBubble()
    },
    'no thnx': () => { NNM.hideTextBubble() }
  }
})
```

# Content Array

It's very likely that at times we'll want to have netnet say a lot more than fits into a single text bubble comfortably. In these sorts of situations we can pass an array of objects into the `NNM.showTextBubble(arr)`, for example:

![netnet dialogue](dialogue-array1.gif)

```js
const arr = [
  { content: 'HTML isn\'t the only type of markup language.' },
  { content: 'Others include MathML and even SVG.' },
  { content: 'Artists like the Graffiti Research Lab have even made their own.'},
  { content: 'It\'s called GML or Graffiti Markup Language.'}
]

NNM.showTextBubble(arr)
```
We can of course pass objects which include the other aforementioned parameters including our own custom options per text bubble, for example:

![netnet dialogue](dialogue-array2.gif)

```js
const arr = [
  {
    content: 'Take a look at this line of code, notice anything?',
    highlight: 10
  },
  {
    content: 'We\'ve changed the way we\'re defining colors.'
  },
  {
    content: 'There are even more ways to specify colors in CSS.',
    options: {
      'launch color widget': () => { openColorWidghet() },
      'cool, i\'ll experiment': () => { NNM.hideTextBubble() }
    }
  }
]

NNM.showTextBubble(arr)
```
The [www/js/TextBubble.js](https://github.com/netizenorg/netnet.studio/blob/master/www/js/TextBubble.js) class (which is what the menu/dialogue system uses behind the scenes when calling `NNM.showTextBubble()`) handles creating "previous" and "next" buttons if/when there is a prior/subsequent text bubble to display. It will additionally add an "ok" button to close the text bubble on the last object which will call. But you can override these defaults by passing in your own options object and using the TextBubble's internal `.next()` and `.prev()` methods:

![netnet dialogue](dialogue-array3.gif)

```js
const arr = [
  {
    content: 'HTML isn\'t the only type of markup language.',
    options: {
      'oh no? what others are there?': (e) => { e.next() }
    }
  },
  {
    content: 'There\'s <a href="https://developer.mozilla.org/en-US/docs/Web/MathML" target="_blank">MathML</a> and <a href="https://developer.mozilla.org/en-US/docs/Web/SVG" target="_blank">SVG</a>.',
    options: {
      'you don\'t say! Are there more?': (e) => { e.next() },
      'wait a sec, go back.':  (e) => { e.prev() }
    }
  },
  {
    content: 'Oh yes! Artists like the Graffiti Research Lab have even made their own.',
    options: {
      'really? What\'s it called?': (e) => { e.next() },
      'wait a sec, go back.':  (e) => { e.prev() }
    }
  },
  {
    content: 'It\'s called GML or <a href="https://en.wikipedia.org/wiki/Graffiti_Markup_Language" target="_blank">Graffiti Markup Language</a>.',
    options: {
      'wait a sec, go back.':  (e) => { e.prev() },
      'cool thnx for the info!': () => { NNM.hideTextBubble() }
    }
  }
]

NNM.showTextBubble(arr)
```

# Non-linear Conversations

![netnet dialogue](dialogue-array4.gif)

What if we want to have a non-linear conversation with netnet? Where the user's option determines which dialogue they see next? In these instances we need to give our content objects an additional `id` property, which can be any string (but need to be unique to other id's in the array). We can then use the TextBubble's internal `.goTo()` method in the option callback functions passing in the id of the content object we want netnet to switch to when the user picks that option.

```js
const arr = [
  {
    id: 'begin',
    content: 'Would you like to experiment a bit more?',
    options: {
      'yes please': (e) => { e.goTo('more-experimenting') },
      'naw, i\'m good': (e) => { e.goTo('finished') }
    }
  },
  {
    id: 'more-experimenting',
    content: 'Ok great, dont\'t forget about the helpful widgets!',
    options: {
      'open color widget': () => { openColorWidget() },
      'open other widget': () => { openOtherWidget() },
      'ok, i\'m done': (e) => { e.goTo('finished') }
    }
  },
  {
    id: 'finished',
    content: 'Great! hope you had a good time!',
    options: {
      'i did, thnx': () => { NNM.hideTextBubble() }
    }
  },
]

NNM.showTextBubble(arr)
```
