`https://netnet.studio/URL_PARAMS#CODE_HASH`

**CODE_HASH**: this is the compressed contents of the HTML/CSS/JS code that was in netnet's editor at the time a share link was generated. It always begins with `#code/` followed by the compressed code. I's usually pretty long, which is why there's also an option to create a short code URL.

**URL_PARAMS**: a netnet URL does not necessarily need to contain any URL parameters, but it can contain any of the following:
- **c**: the value of this param is a shortcode, a reference to an entry in netnet's database for a CODE_HASH a student chose to shorten to avoid having such a long URL. an example would look like: `https://netnet.studio/?c=0`
- **tutorial**: the value of this param is the name of a tutorial to automatically load, for example `https://netnet.studio/?tutorial=what-is-code`
- **layout**: the value of this param is the type of layout netnet should display on load, options include: welcome, separate-window, dock-left, dock-bottom, full-screen, for example: https://netnet.studio/?layout=dock-left
- **gh**: the value of this param contains info for a project hosted on GitHub. It should include 3 values separated by `/`, the GitHub username, the name of the repository and the particular branch, for example `https://netnet.studio/?gh=username/myproject/main`
