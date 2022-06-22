# Setup Local Development Environment

netnet.studio is almost entirely a client-side application, but there is some server side logic. For this reason we need to have [nodejs](https://nodejs.org/en/) installed (to get things setup and run the server) as well as [git](https://git-scm.com/). Assuming you have both installed, you can setup a local development environment in a couple easy steps:

1. First, [fork](https://guides.github.com/activities/forking/) the netnet.stuio repo and then clone it to your local computer (replacing "YOUR_USER_NAME" in the git URL below with your own)

```
git clone https://github.com/YOUR_USER_NAME/netnet.studio.git
```

2. Then you'll need to `cd` (change directory) into the netnet.studio folder and create and checkout a new "dev" branch

```
cd netnet.studio
git checkout -b dev
```

3. now let's setup remote upstream 

```
git remote add upstream https://github.com/netizenorg/netnet.studio.git
```

4. lastly run the setup. This will create the `.env` file (setting the server's default port to 8001) and download all the dependencies (ie. creating the `node_modules` folder)

```
npm run setup
```

# Development Notes

### running the server locally

```
node server
```
Then visit http://localhost:8001 in the browser (assuming you haven't changed the default port number in the `.env` file from 8001 to something else).


### keeping things consistent with our style guide

We're using [standardJS](https://standardjs.com/) as our style guide, so before pushing any code we should check that everything's tidy by running:
```
npm run lint
```
But that can get annoying, so it's better to just install a [standard plugin](https://standardjs.com/#are-there-text-editor-plugins) for your preferred code editor. This way we do our linting as we code and not have to worry about running this command and then going through all the required changes in order to conform to the style guide after the fact.

When writing any CSS, we're doing our best to stick to [BEM](http://getbem.com/introduction/), refer to this post on [CSS-Tricks](https://css-tricks.com/bem-101/) for a general introduction.

### Updating Dependencies

There are a few dependencies that we (@netizenorg) or Nick (@nbriz) maintain in separate repos, most important of which is netnet's code editor which is an instance of netizen's [netitor](https://github.com/netizenorg/netitor). When updates are pushed to these separate repos you'll need to update your local copy of these modules. The following npm scripts can be used to update these dependencies:

- to update the [netitor](https://github.com/netizenorg/netitor) run `npm run update-netitor`
- to update [Color.js](https://github.com/nbriz/Color) run `npm run update-color`
- to update [Maths.js](https://github.com/nbriz/Maths) run `npm run update-maths`
- to update [Averigua.js](https://github.com/nbriz/Averigua) run `npm run update-averigua`
- to update [FileUploader](https://github.com/nbriz/FileUploader) run `npm run update-dev`

When in doubt, you can always delete your entire `node_modules` folder and simply run `npm install` to download a fresh copy of all the dependencies (including 3rd party server side dependencies, listed in our [package.json](https://github.com/netizenorg/netnet.studio/blob/master/package.json)).

### GitHub Integration

netnet allows its netizens to open any of their GitHub repos (assuming they're web projects) in the studio as well as save (commit, push, etc) changes they make in the studio back to their GitHub accounts. If you want to test this functionality locally and/or work on any aspects of the code base that deals with it, you'll need to [generate some GitHub credentials](GitHub-Integration). If you don't plan on testing this functionality locally, then you don't want to worry about this.
