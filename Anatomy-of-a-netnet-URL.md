There are different ways to preload content, like sketches, examples and tutorials by addding URL parameters (aka [query strings](https://en.wikipedia.org/wiki/Query_string)) and/or URL hashes (aka [URI fragmets](https://en.wikipedia.org/wiki/Query_string)). You can also combine URL parameters and URL hashes, so long as the hash is written after the URL params, for example: https://netnet.studio/?layout=dock-left#code/eJyzSU7NK0ktsuNSUPBIzcnJVwjPL8pJUQjPTElVCE9NUuSy0YeqAAAk0A2e

## URL Hashes

a netnet URL does not necessarily need to contain any hashes, but it can contain either of the following:

- **CODE_HASH**: this is the compressed contents of the HTML/CSS/JS code that was in netnet's editor at the time a share link was generated. It always begins with `#code/` followed by the compressed code, for example: https://netnet.studio/#code/eJyzSU7NK0ktsuNSUPBIzcnJVwjPL8pJUQjPTElVCE9NUuSy0YeqAAAk0A2e This code can get pretty long, which is why there's also an option to create a short code URL (see the **c** URL param below)

- **SKETCH_HASH**: adding the `#sketch` hash to netnet's URL will automatically load netnet to it's 'dock-left' display with a blank file and skips the default greeting process. for example: https://netnet.studio/#sketch

## URL Params

a netnet URL does not necessarily need to contain any URL parameters, but it can contain different combinations of any of the following:

- **tutorial**: the value of this param is the name of a tutorial to automatically load, for example https://netnet.studio/?tutorial=what-is-code you can also start the tutorial at a particular time point by specifying a value in seconds using the `t` param, for example: https://netnet.studio/?tutorial=what-is-code&t=60 (this will start the tutorial 1min in)
- **ex**: the value of this param is the id of an example in netnet's [example database](https://github.com/netizenorg/netnet.studio/blob/master/data/examples-urls.json), for instance: https://netnet.studio/?ex=7
- **w**: the value of this param is the key name of any netnet widget you want automatically opened as soon as netnet loads, for example: https://netnet.studio/?w=tutorials-guide
- **c**: the value of this param is a shortcode, a reference to an entry in netnet's database for a CODE_HASH a student chose to shorten to avoid having such a long URL, for example: https://netnet.studio/?c=6
- **layout**: the value of this param is the type of layout netnet should display on load, options include: welcome, separate-window, dock-left, dock-bottom, full-screen. It assumes you are also sharing a sketch (either via a short **c** code or a `#code/` hash) for example: https://netnet.studio/?c=6&layout=dock-left
- **gh**: the value of this param contains info for a project hosted on GitHub. It should include 3 values separated by `/`, the GitHub username, the name of the repository and the particular branch, for example https://netnet.studio/?gh=netizenorg/browserfest-demos/main

