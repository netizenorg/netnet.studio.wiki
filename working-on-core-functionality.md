¤¸¸.•´¯`•¸¸.•..>> WIP!!! <<..•.¸¸•´¯`•.¸¸¤

### Writing styles in the core repository

To maintain consistency, styles are written using [BEM](https://getbem.com/introduction/) as a class-naming methodology, while declarations are loosely based on [Idiomatic CSS](https://github.com/necolas/idiomatic-css).

Don't worry if these concepts are unfamiliar! These aren't strict rules -- we're still working on refactoring older CSS to comply as with this as I write it -- but having these systems as guidelines may make it easier to write or find CSS in the repository if you're a new or returning contributor.

## BEM

BEM stands for **Block**, **Element**, **Modifier**. It is a methodology of writing class names.

A "**block**" is a class describing something unique on the page that is independent and meaningful on its own. It can be used in one or more locations. Its class name is an opportunity to straightforwardly describe what it is naming, and should be written in kebob case.

An example would be `.pill-btn` taken from `core/styles/buttons.css`.
```
.pill-btn {
  position: relative;

  padding: 5px 15px;
  border: none;
  border-radius: 25px;
  margin-right: 0 5px 0 0;

  color: var(--bg-color);
  background: var(--fg-color);

  ...
}
```

An **element**, on the other hand, is entirely dependent on an established block. In other words, it denotes a part of a block that is inside of -- and only meaningful within -- a parent block. Thinking of the cascade, elements don't inherit their parent block's styles, which is why it's not a modifier. They are, however, semantically tied to their parent blocks due to their specificity to them. It's written using two underscores to denote its element status: `[parent-block]__[child-element]`. 

Good examples of elements can be found in `widgets/styles.css`.
```
.widget {
  position: absolute;

  min-width: 200px;
  min-height: 150px;
  
  ...
}

.widget__top {
  display: flex;
  justify-content: space-between;
  align-items: center;

  ...
}
```

While `.widget` is a block to declare general styles for the entirety of a widget, `.widget__top` is an element that declares styles only for the top portion of a widget (I can add an image here later to better describe this). It's not used anywhere else on the site.

Now, onto **modifiers**! Once a block or element is established, there may be variations of it for altered use across the site. This is where modifiers come in, distinguished by adding a `--[modifier]` flag to the parent class name. Modifiers can be used on a block or element class to change an aspect of its parent's behavior. They are additive, meaning one block or element can take many modifiers, if necessary. Modifier classes should declare only what it intends to change about its parent class.

An example would be `.pill-btn`'s `--secondary` state, which features alternative colors and slightly different sizing, used in various cases across netnet (to denote a different meaning or to maintain visibility).
```
.pill-btn--secondary {
  display: inline-block;

  padding: 5px 10px;
  border: 1px solid var(--netizen-meta);

  color: var(--netizen-meta);
  background-color: var(--bg-color);

  ...
}
```

When writing HTML, modified classes should be used succeeding their parent classes, offering various ways to mix and match core design elements with modified states. Using the two above examples together to create a pill button and a secondary pill button, respectively, would look like this in HTML:

```
<button class="pill-btn></button>
<button class="pill-btn pill-btn--secondary"></button>
```

## Idiomatic CSS