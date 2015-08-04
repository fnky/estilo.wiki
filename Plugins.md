The main purpose of **estilo** is to be modular, decoupling tasks from each other to their respective functionality. You can use plugins to parse stylesheets, generate templates and anything in between.

Plugins are divided into separate groups

- **Parsers** — parses the language and outputs an [Abstract Syntax Tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree) (_AST_).
- **Templates** — used to structure the output, being it [Markdown](http://daringfireball.net/projects/markdown/), [man page](https://da.wikipedia.org/wiki/Man_page), or simply plain HTML.

> By default, templates are written in Jade. However, you can use any template engine you wish. [Read more about templates](templates).