The [Convo](https://github.com/netizenorg/netnet.studio/blob/master/www/js/Convo.js) class can be used to create conversations, netnet's interactive speech bubbles.

# Instantiating a Conversation

When instantiating a new convo it should be assigned to the `window.convo` object, for example:
```js
window.convo = new Convo({
  content: 'Hey there, <input placeholder="what\'s new?">',
  options: {
    'that\'s what': (c, t) => {
      const v = t.$('input').value
      // do something with input value
    },
    'nothing much': (c) => c.hide()
  }
})
```
The objects object contains keys (the text to display in the button) with functions as values (which runs the user clicks that button). The function is passed two arguments, the first is the instance of the conversation object, which we can use to run Convo methods which include `hide()` to close the text bubble, `next()` and `prev()` which can be used to jump to the next or previous object (assuming we passed an Array of objects into the `new Convo(array)` constructor) and `goTo(id)`.

# Content Object and Arrays

A **Content Object** looks very similar to those created for Tutorials. At the very least it requires a 'content' property (the HTML or text to display in the speech bubble):
```js
{
  content: 'Oh <b>hello!</b>'
}
```
It could also contain the following optional properties:
```js
{
  before: () => {/* function to call before text bubble appears */},
  content: 'Oh <b>hello!</b>',
  code: '<h1>code to be injected into netitor at this step</h1>',
  edit: false, // should netitor be editable during this step
  highlight: { // highlight code in the editor for this step
    startLine: 10, // the line to start highlighting on
    startCol: 16, // the column on that line to start on
    endLine: 10, // the line to end highlighting on
    endCol: 22, // the column on that line to end on
    color: 'rgba(0, 255, 0, 0.5)' // highlight color
  },
  layout: 'dock-left', // change layout when bubble appears
  opacity: 0.5, // change opacity when bubble appears
  after: () => {/* function to call after text bubble appears */},
}
```
We can optionally create our own 'options' (the buttons which appear bellow the text bubble)
```js
{
  content: 'Oh <b>hello!</b>',
  options: {
    'oh hi': (e) => e.hide()
  }
}
```
If we create an Array of content objects then we can jump from one to the other by using the `goTo('some-id')` method and passing the `id` of the content object to switch to when the user clicks that option.
```js
new Convo([{
  content: 'Oh <b>hello!</b>',
  options: {
    'oh hi': (e) => e.goTo('good-bye')
  }
}, {
  id: 'good-bye',
  content: '<b>bye bye now</b',
  options: {
    'bye bye': (e) => e.hide()
  },
}])
```
We can also create an Array of content objects without id's or options and the Convo will automatically create **next** and **previous** buttons:
```js
new Convo([
  { content: 'Oh <b>hello!</b>' },
  { content: '<b>bye bye now</b>' }
])
```

# A Conversation in Practice

We want to keep as much netnet dialogue as we can in the [www/convos](https://github.com/netizenorg/netnet.studio/tree/master/www/convos) folder, so that we can have a single location to focus on when writing netnet dialogue (rather than having dialogue sprinkled throughout the code base). The following sections explain how to organize that data.

## Saving Conversation Data

All convos should be saved in their own sub-directory in the [www/convos](https://github.com/netizenorg/netnet.studio/tree/master/www/convos) directory. A convo directory can have an optional `files` sub directory if our convo has any assets (for example images we want to open in Widget). If nothing else, a convo directory needs to have an `index.js` file which looks like:
```js
window.convos['directory-name'] = (self) => {
  return {
    'first-convo': {/* content object, or array of content objects */},
    'another-one': {/* content object, or array of content objects */},
    'last-chat': {/* content object, or array of content objects */},
  }
}
```
for example:
```js
window.convos['directory-name'] = (self) => {
  return {
    'first-convo': [{
      content: 'Oh <b>hello!</b>',
      options: {
        'oh hi': (e) => e.goTo('good-bye')
      }
    }, {
      id: 'good-bye',
      content: '<b>bye bye now</b',
      options: {
        'bye bye': (e) => e.hide()
      },
    }]
  }
}
```

## Instantiating Conversation Data

The convos property should have the same name as the folder we created for this file. It's value should be a function which returns the scope, or really any value, passed into it when called. For example, saying your crating a conversation inside of a new Widget class. You would do something like this in the constructor:
```js
// inside a widget's constructor
this.convos = null
window.utils.loadConvoData('functions-menu', () => {
  // NOTE: we need to rerun the function below anytime a convo which relies on
  // localStorage data is going to launch (to ensure latest data)
  this.convos = window.convos['functions-menu'](this)
})
```

### Next: [Creating Tutorials](https://github.com/netizenorg/netnet.studio/wiki/Creating-Tutorials)
