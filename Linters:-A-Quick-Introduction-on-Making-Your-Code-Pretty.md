[Linters](https://en.wikipedia.org/wiki/Lint_(software)) are cool little programs that find style errors and bugs in your code. In order keep your code clean, we highly recommend you install them and use them while coding, because we won’t accept your pull request unless it adheres to our style guidelines. Linters can be added in many different places in your workflow, but our recommendation is to integrate them directly into your text editor. Both [Atom](https://atom.io) and [Sublime](http://www.sublimetext.com) have plugins for most linters.

## Atom Setup
Atom’s linter plugin is called [linter](https://atom.io/packages/linter). Easy to remember, right? It’s also easy to install: just paste `apm install linter` into your terminal. If you’re curious as to what languages are supported, check out [this link](http://atomlinter.github.io).

## Sublime Setup
For Sublime, there’s a plugin called [SublimeLinter](http://www.sublimelinter.com/en/latest/). Hopefully, you’re using [Package Control](https://packagecontrol.io) (and if you aren’t, you should probably [install](https://packagecontrol.io/installation) it!). You can just search `linter` and `SublimeLinter` should come up. Install it and restart Sublime.

## Languages
### HTML
For HTML, we use a linter called [HTMLHint](http://htmlhint.com). You can install it with the command:
`npm install htmlhint -g`.

It’s configuration is stored in a file called `.htmlhintrc`.

You’re also going to need to install to corresponding HTMLHint plugin for your text editor. ([Atom](https://atom.io/packages/linter-htmlhint), [Sublime](https://packagecontrol.io/packages/SublimeLinter-contrib-htmlhint)) Be sure to read over their setup and installation docs.

### CSS/SASS
The linter we use for these wonderful style sheet languages is [stylelint](https://stylelint.io). It, just like HTMLHint is installed via npm: `npm install -g stylelint`.

You also need the corresponding plugin. ([Atom](https://atom.io/packages/linter-stylelint), [Sublime](https://packagecontrol.io/packages/SublimeLinter-contrib-stylelint))

Also, you’re gonna want to run the command `npm install`.

### Javascript
It’s called [ESLint](http://eslint.org/). Guess how it’s installed. That’s right, the node package manager. `npm install -g eslint`. ([Atom](https://atom.io/packages/linter-eslint), [Sublime](https://packagecontrol.io/packages/SublimeLinter-contrib-eslint))
