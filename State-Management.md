The [StateManager.js](https://github.com/netizenorg/netnet.studio/blob/master/www/js/StateManager.js) class (instantiated as the global variable `STORE`) is netnet's State Managment system. It's worth noting that some parts of netnet's state are managed elsewhere. Specifically, the netitor's history (in terms of the actual code we type into it) is managed by the netitor instance `NNE`. Also, widgets && other smaller components *might* handle certain details regarding their state (like that of it's view/presentation) on their own (managed by the instances of the other Manager classes, see the [Project Architecture Wiki](https://github.com/netizenorg/netnet.studio/wiki/Project-Architecture) for more on that)

- [the Basics](https://github.com/netizenorg/netnet.studio/wiki/State-Management#the-basics)
- [Dispatching Actions (ie. changing state)](https://github.com/netizenorg/netnet.studio/wiki/State-Management#dispatching-actions-ie-changing-state)
- [Checking the Current State](https://github.com/netizenorg/netnet.studio/wiki/State-Management#checking-the-current-state)
- [Subscribing to Changes](https://github.com/netizenorg/netnet.studio/wiki/State-Management#subscribing-to-changes)
- [Future Thoughts](https://github.com/netizenorg/netnet.studio/wiki/State-Management#future-thoughts)


## a note on the "Flux" architecture

Our StateManager.js is modeled on the
"[Flux](https://medium.com/hacking-and-gonzo/flux-vs-mvc-design-patterns-57b28c0f71b7)" state management design pattern. Managing state on large "single-page" web-apps comes with a slew of challenges (in part due to the JS and the web's "asynchronousity") which can lead to a host issues, like "race-conditions" (when call function1 returns after call to function2). There are a handful of libraries used in conjunction with popular frameworks that implement this pattern (like Redux which is often used with React, or Vuex which is used with Vue). The basic premise is this, as opposed to some traditional MVC frameworks which can often have two-way-binding between the model and the view (ex: Ember, Angular and Vue when used without Vuex), the idea behind the Flux pattern is that by imposing certain principles in the data flow (namely that it always move in one direction), state mutations become much more predictable and easier to track and debug.

# the Basics

In a nutshell, the idea is we keep netnet's high-level state in a single object, which looks like this:
```js
{
  layout: 'welcome', // netnet's layout
  opacity: 1, // netnet's opacity
  editable: true, // is netitor currently editable
  hash: 'no-hash', // whether or not we have a #code/...hash in the URL
  theme: 'dark', // netnet's current color theme
  background: false, // false means we've got a gradient bg instead of solid
  widgets: [], // widgets which have been opened during this session
  tutorials: [], // metadata list of 'in-house' tutorials
  menu: false, // displaying main menu or not
  eduinfo: { display: false, payload: null }, // current edu-info data
  errors: { display: false, index: -1, list: [] }, // current errors data
  tutorial: { display: false, url: null, id: null, steps: {} } // current tutorial data
}
````
Following the flux pattern, we manage iterations of state in a single "store" object (hence the name of our global variable `STORE`). netnet's current state at any given moment can be accessed via `STORE.state`, for example `STORE.state.layout` will return something like `'dock-left'`.

**WE SHOULD NEVER CHANGE THE VALUE OF ANY STATE PROPERTIES DIRECTLY**, this goes against the flux pattern and would defeat the purpose. Instead, we dispatch "actions", which looks something like this:
```js
// changes netnet's layout to 'dock-left'
STORE.dispatch('CHANGE_LAYOUT', 'dock-left')
```
This ensures that "one-way-data-flow". Internally this dispatches triggers an "action creator", which returns an action object, which is an object with a type property (in this case 'CHANGE_LAYOUT') and a data property (in this case 'dock-left'). Internally the action creators handle lower level logic pertaining to certain action types, for example `STORE.dispatch('INCREASE_OPACITY', 0.5)` increases the opacity by 0.5, but the action creator will ensure the current opacity never exceeds 1 or falls below 0.

Internally, the StateManager usese these actions to determine how the state should change. The actions traverse down the one way data flow into internal functions known as "reducers". These are "[pure functions](https://medium.com/javascript-scene/master-the-javascript-interview-what-is-a-pure-function-d1c076bec976)" which return new versions of the state based on the action it received. It's worth mentioning this internal behavior because it highlights an important point in the flux philosophy: netnet's current state object never changes, rather a new changed version/instance of the state gets created by these reducers. This comes with all sorts of benefits (but I'll reserve those thoughts for the "Future Thoughts" section below). This new state object then gets passed to the StateManager's internal "render" function which handles updating netnet's view to reflect the new state.


# Dispatching Actions (ie. changing state)

Again, we should **NEVER** alter netnet's `STORE.state` object directly, the proper way to change (or "mutate") state is by *dispatching* an *action*. An action is usually dispatched when some event happens (ex: a user interaction). When creating widgets or tutorials that need to change netnet's state at any given time use the action types listed below. (**NOTE** a quick way to test these out is to open the JavaScript console in the browser and paste them in)

### general action types

There are 3 types of actions used to change the WindowManager's layout, as a reminder the different layouts in order are: 'welcome', 'separate-window', 'dock-left', 'dock-bottom' and 'full-screen'
```js
// will switch to the next layout in the order
STORE.dispatch('NEXT_LAYOUT')
// will switch to the previous layout in the order
STORE.dispatch('PREV_LAYOUT')
// will switch to the specified layout
STORE.dispatch('CHANGE_LAYOUT', 'full-screen')
```

There are also 3 types of actions for changing netnet's opacity:
```js
// increase current opacity by 0.1
STORE.dispatch('INCREASE_OPACITY', 0.1)
// decrease current opacity by 0.1
STORE.dispatch('DECREASE_OPACITY', 0.1)
// change opacity to 1
STORE.dispatch('CHANGE_OPACITY', 1)
```

To change netnet's color theme call
```js
STORE.dispatch('CHANGE_THEME', 'monokai')
```

There may be instances during a tutorial where we want to disable the user's ability to edit code in the netitor momentarily, to do this we use:
```js
STORE.dispatch('ENABLE_EDITING')
STORE.dispatch('DISABLE_EDITING')
```

To toggle the main menu simply call
```js
STORE.dispatch('TOGGLE_MENU')
```

To "save" the current netitor data to the URL (in order share the sketch by sharing the URL and not having to actually save the data on a server or to a file) you can dispatch the following action and the URL will automatically update
```js
STORE.dispatch('SHARE_URL')
```

### widget action types

If at any point in a tutorial (or elsewhere in the app) we create a new widget, we should let the StateManager know of it's existence so that the widget also shows up in the main-menu's widget sub-menu (the StateManager also uses this to keep track of which Widgets are most commonly used during a session), here's an example where we create a widget and let the StateManager know about it:

```js
const w = new Widget({
  title: 'welcome screen',
  content: `<h1>welcome</h1><p>this is the welcome screen</a>`
})

STORE.dispatch('LOAD_WIDGETS', { welcome: w })
```
the object passed along with this action can have as many key/value pairs, where the key (property name) is what you want the reference name of the widget to be (this needs to be unique to all other widgets) and the value is the instance of the new widget. To check the names of the widgets currently in existence references the global `WIDGETS` object (for ex: `Object.keys(WIDGETS)` will return an array of all it's properties)

To open and close (ie. show/hide) a previously instantiated widget use the following:
```js
STORE.dispatch('OPEN_WIDGET', 'welcome')
STORE.dispatch('CLOSE_WIDGET', 'welcome')
```

To delete a widget from memory use the following action:
```js
STORE.dispatch('DELETE_WIDGET', 'welcome')
```

### netitor edu-info and error actions types

These actions are used by the netitor to display errors and edu-info, but I imagine at times a widget or tutorial may want netnet to let the user know about something, be it some issue (ie `_ERROR_`) or some information (ie. `_EDU_`):

```js
// example edu-object, includes the content to be displayed
// in the text bubble, as well as the "options" or buttons
// that will appear below, where the key is the text content
// and the value is the function to callback when clicked
const eduInfoObj = {
  content: 'this is some information',
  options: {
    'ok': () => { STORE.dispatch('HIDE_EDU_TEXT') }
  }
}

STORE.dispatch('SHOW_EDU_ALERT', eduInfoObj)
STORE.dispatch('HIDE_EDU_ALERT')
STORE.dispatch('SHOW_EDU_TEXT', eduInfoObj)
STORE.dispatch('HIDE_EDU_TEXT')

// example error object.
const errorObj = {
  type: 'warning',
  line: 12,
  content: 'you did a thing wrong here',
  options: {/* buttons */}
}

STORE.dispatch('SHOW_ERROR_ALERT', errorObj)
STORE.dispatch('SHOW_ERROR_TEXT', errorObj)

// the data passed with those actions could alternatively
// be an array of such objects. when this is the case
// the callback functions in the options object can
// dispatch the following actions to jump between them
STORE.dispatch('NEXT_ERROR')
STORE.dispatch('PREV_ERROR')

// maintains data in state, but momentarily hides the alert
STORE.dispatch('HIDE_ERROR_ALERT')
// maintains data in state, but momentarily hides text bubble
STORE.dispatch('HIDE_ERROR_TEXT')
// clears the error data from state
STORE.dispatch('CLEAR_ERROR')
```

### tutorial action types

It's unlikely that any widgets will need to make use of these actions, but they are used by the [TutorialManager.js](https://github.com/netizenorg/netnet.studio/blob/master/www/js/StateManager.js) as well as in tutorial steps (see the [Creating Tutorials](https://github.com/netizenorg/netnet.studio/wiki/Creating-Tutorials) wiki for more info).

```js
// this is called by the Tutorials Sub Menu Widget (www/widgets/MenuFunctions.js)
// used to load initial list of in-house (locally hosted) tutorials
STORE.dispatch('TUTORIAL_DATA', data) // array of the metadata.json objects

// this is called by the TutorialManager when a new tutorial is loaded
STORE.dispatch('LOAD_TUTORIALS', data) // { steps, id, editable }

// to jump to a particular step
STORE.dispatch('TUTORIAL_GOTO', 'intro') // for non-linear tutorials
STORE.dispatch('TUTORIAL_NEXT_STEP') // for linear tutorials
STORE.dispatch('TUTORIAL_PREV_STEP') // for linear tutorials

// momentarily hide netnet's text bubble, but keep the tutorial data loaded
STORE.dispatch('HIDE_TUTORIAL_TEXT')

// should be dispatched at the end of the tutorial
STORE.dispatch('TUTORIAL_FINISHED')
```

# Checking the Current State

We can of course check any state property directly, something like:
```js
if (STORE.state.opacity === 0) {
  // do a thing...
}
```
But for more complex queries there's the `.is()` method which return either `true` or `false` and can be used to check for the following:
```js
// is netnet showing us anything at the moment?
// is the menu open or is an alert or text bubble present?
STORE.is('SHOWING')
// is the menu specifically open
STORE.is('SHOWING_MENU')
// is there text bubble open
STORE.is('SHOWING_TEXT')
// or is there an alert open
STORE.is('SHOWING_ALERT')

// is netnet currently showing us some edu-info
// from the user having double clicked a piece
// of syntax in the netitor
STORE.is('SHOWING_EDU')
// is that info present in a text bubble?
STORE.is('SHOWING_EDU_TEXT')
// or is the 'information' alert bubble up
STORE.is('SHOWING_EDU_ALERT')

// is netnet currently showing us an error
STORE.is('SHOWING_ERROR')
// is that error present in a text bubble?
STORE.is('SHOWING_ERROR_TEXT')
// or is the error/warning alert bubble up
STORE.is('SHOWING_ERROR_ALERT')

// is the specified widget currently open
STORE.is('WIDGET_OPEN', 'widget keyname')

// does netnet have a tutorial currently loaded
STORE.is('TUTORIAL_LOADED')
```

As mentioned earlier, the StateManager also keeps track of the state changes in `STORE.history`, while you can write your own logic to compare the current state to previous states as far back in netnet's history as you'd like, you can quickly access the state immediately preceding the current state `STORE.state` by querying `STORE.prior`. There is also an `.didChange()` method you could use to quickly see if a particular property of the state changed between the most recent action and the one that immediately preceded it, for example:
```js
// always returns a boolean, true/false
STORE.didChange('layout') // did the layout change?
STORE.didChange('tutorial.id') // did the current id (ie. step) change?
STORE.didChange('tutorial') // has any part of the tutorial changed?
// ...etc
```

# Subscribing to Changes

If you're creating a widget that needs to react to changes in the state you can register listeners in it's constructor using the `.subscribe(property, callback)` method. The first argument is the property to watch and the second is the callback function to run if/when it changes.

Similar to the `.didChange()` method mentioned above, the property should be written as a string, ex: 'layout' (to listen for changes in netnet's layout) or 'tutorial' to listen for changes in tutorial data. Some state properties (eduinfo, errors, tutorial) have sub-properties, if you'd like to watch for changes in a sub-property only you can pass a string with the dot notation like `tutorial.id`, which will listen specifically for changes in the current 'id', (ie. if we've changed steps) and will ignore changes to `tutorial.display` (ie. if the text bubble was hidden as a result of some other interaction).

The callback function gets passed the current value of the property you're listening for, here's an example of what it looks like to setup a listener:

```js
// will log every time the theme changes
STORE.subscribe('theme', (theme) => {
  console.log(theme)
})

// will log every time we change steps in the tutorial
STORE.subscribe('tutorial.id', (id) => {
  // ...id of the current step in the tutorial
  console.log(id)
})
```

# Future Thoughts
## a few other misc potential benefits

As mentioned above in "the Basics" section, in order to change state we have to dispatch an "action". Internally the StateManager defines how an action changes the state by passing the data to "action creator" methods which then pass augmented data to "reducers", pure functions which don't *alter* the state, but rather return new instances of it. One benefit of that is that we can keep track of previous verisons of the state, which we are doing in the `STORE.history` object which contains every previous iteration of the state in the `STORE.history.states` array, as well as the actions that triggered that state change in the `STORE.history.actions` array.

We're not really making much use of these history array's right now, but this opens the door to all kinds of possibilities: being able to time travel back and fourth through different states, being able to record and replay states (think debugging) each attributed to a particular action (or rather recording/replaying the actions to be more specific). Just something we might want to consider in the future, not just for debugging but maybe also to test/study the way folks use/navigate through netnet.

### Next: [Creating Widgets](https://github.com/netizenorg/netnet.studio/wiki/Creating-Widgets)
