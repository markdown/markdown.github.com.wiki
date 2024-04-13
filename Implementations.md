There are many different implementations of the markdown parser. The following is intended to assist in choosing the implementation that works best for you.

Note that this is a list of libraries which implement a markdown parser. There may be various editors, websites, command line scripts, and other tools which use any one of these implementations behind the scenes. This list does not include those tools.

List of [CommonMark](http://commonmark.org/) implementations can be found at [commonmark wiki page](https://github.com/jgm/CommonMark/wiki/List-of-CommonMark-Implementations).

| Name                         | Language            | Output Formats                                                 | Extras?  | Description
| ----                         | --------            | --------------                                                 | -------  | -----------------------------------
| [md2html.awk]                | Awk                 | (X)HTML                                                        | ?        | An Awk implementation.
| [markdown.bash]              | Bash                | (X)HTML                                                        | No       | A UNIX bash script using mostly Sed.
| [Discount]                   | C                   | (X)HTML                                                        | Yes      | A pure C implementation with extras.
| [Hoedown]                    | C                   | (X)HTML                                                        | Yes      | A fork of Sundown.
| [libpandoc]                  | C                   | many (see Pandoc)                                              | Yes      | A C binding to Pandoc.
| [peg-markdown]               | C                   | (X)HTML                                                        | Yes      | A C implementation using a PEG Grammar.
| [peg-multimarkdown] & [fork] | C                   | (X)HTML                                                        | Yes      | A C implementation of MultiMarkdown.
| [Sundown]                    | C                   | (X)HTML                                                        | Yes      | A pure C implementation with extensions.
| [MarkdownSharp]              | C# (.NET)           | (X)HTML                                                        | ?        | A C# implementation used by Stack Overflow.
| [MoonShine]                  | C# (.NET)           | (X)HTML                                                        | Yes      | A .NET binding to Sundown.
| [Sundown.net]                | C# (.NET)           | (X)HTML                                                        | Yes      | A .NET binding to Sundown.
| [MarkdownDeep]               | C# and Javascript   | HTML                                                           | Yes      | Open-source implementation of Markdown for C# and Javascript
| [Lowdown]                    | Chicken Scheme      | SXML                                                           | No?      | A pure Chicken Sceme implementation.
| [markdown-clj]               | Clojure             | (X)HTML                                                        | ?        | Compiles to both Clojure and ClojureScript.
| [Blackfriday]                | Go                  | HTML & LaTeX                                                   | No       | A pure Go implementation.
| [Goldmark]                   | Go                  | HTML                                                           | Yes      | Go implementation compliance with CommonMark.
| [Goskirt]                    | Go                  | (X)HTML                                                        | Yes      | Go bindings to Sundown.
| [Lute]                       | Go                  | HTML                                                           | Yes      | Go implementation compliance with CommonMark/GFM.
| [upskirt.go]                 | Go                  | (X)HTML                                                        | Yes      | Simplified Go bindings to Sundown.
| [Pandoc]                     | Haskell             | (X)HTML, Slidy, Slideous, S5, DZSlides, docx, ODT, OpenDocument, EPUB, DocBook, GNU TexInfo, Groff man pages, LaTeX, ConTeXt, LaTeX Beamer slides, PDF via LaTeX, Markdown, reStructuredText, AsciiDoc, MediaWiki markup, Emacs Org-Mode, Textile | Yes      | A superset Haskell implementation. Also accepts input in reStructuredText, textile, HTML, DocBook, or LaTeX. |
| [Sundown HS]                 | Haskell             | (X)HTML                                                        | Yes      | A Haskell binding to Sundown.
| [markdown4j]                 | Java                | (X)HTML                                                        | Yes      | A MarkdownJ fork with extensions.
| [MarkdownJ]                  | Java                | (X)HTML                                                        | No       | A pure Java implementation.
| [MarkdownPapers]             | Java                | AST                                                            | ?        |A JAVACC grammar definition that produces an abstract syntax tree (AST).
| [pegdown]                    | Java                | (X)HTML                                                        | Yes      | A pure Java PEG Grammar.
| [Txtmark]                    | Java                | (X)HTML                                                        | Yes      | A pure Java implementation.
| [markdown-js]                | JavaScript          | (X)HTML                                                        | No       | A pure JavaScript implementation.
| [markdown-to-jsx]                | JavaScript          | (X)HTML                                                        | Yes       | A pure JavaScript implementation that outputs as React JSX.
| [marked]                     | JavaScript          | (X)HTML                                                        | Yes      | A pure JavaScript implementation.
| [MarkitJS]                     | JavaScript          | (X)HTML                                                        | Yes      | A pure JavaScript implementation.
| [remark]                     | JavaScript          | (X)HTML                                                        | Yes      | A pure JavaScript implementation.
| [Showdown]                   | JavaScript          | (X)HTML                                                        | No       | A pure JavaScript implementation.
| [CommonMark.jl]              | Julia               | HTML and LaTeX                                                 | Yes      | Pure Julia implementation with CommonMark compliance and extensions.
| [lua-discount]               | Lua                 | (X)HTML                                                        | Yes      | Lua bindings to Discount.
| [Lunamark]                   | Lua                 | HTML, dzslides, Docbook, ConTeXt, LaTeX, and Groff man         | Yes      | A PEG grammar in Lua.
| [markdown.lua]               | Lua                 | (X)HTML                                                        | ?        | A pure Lua implementation.
| [node-discount]              | Node.js             | (X)HTML                                                        | Yes      | Node.js bindings to Discount.
| [node-markdown]              | Node.js             | (X)HTML                                                        | No       | Node.js wrapper for Showdown.
| [node-multimarkdown]         | Node.js             | (X)HTML                                                        | Yes      | Node.js wrapper for Multimarkdown.
| [RoboSkirt]                  | Node.js             | (X)HTML                                                        | Yes      | Node.js bindings to Sundown.
| [texts.js]                   | Node.js/JavaScript  | HTML5, XeLaTeX and Pandoc JSON                                 | ?        | A Markdown subset only.
| [CocoaMarkdown]              | Objective-C         | (X)HTML                                                        | No       | A direct port of markdown.pl to Objective-C.
| [GHMarkdownParser]           | Objective-C         | (X)HTML                                                        | Yes      | An Objective-C binding to Discount.
| [MMMarkdown]                 | Objective-C         | (X)HTML                                                        | Planned? | A pure Objective-C static library.
| [OMD]                        | OCaml               | HTML, Markdown                                                 | Yes      | A pure OCaml implementation.
| [markdown.pl]                | Perl                | (X)HTML                                                        | No       | The original implementation.
| [MultiMarkdown]              | Perl                | HTML, PDF, OPML, OpenDocument                                  | Yes      | A superset of Markdown.
| [text-markdown]              | Perl                | (X)HTML                                                        | Yes      | The Perl Text::Markdown CPAN module.
| [markdown]                   | Perl 6              | (X)HTML                                                        | ?        | A Perl 6 implementation of Markdown.
| [cebe/markdown]              | PHP                 | (X)HTML                                                        | Yes      | A fast and highly extensible PHP implementation.
| [markdown-oo-php]            | PHP                 | (X)HTML                                                        | Yes      | An object-oriented PHP library.
| [Parsedown Extra]            | PHP                 | (X)HTML                                                        | Yes      | A fast and extensible Markdown Extra parser
| [Parsedown]                  | PHP                 | (X)HTML                                                        | Yes      | A fast and extensible Markdown parser
| [PHP Markdown Extra]         | PHP                 | (X)HTML                                                        | Yes      | A superset of Markdown in PHP.
| [PHP Markdown]               | PHP                 | (X)HTML                                                        | No       | A PHP implementation.
| [PHP-Sundown]                | PHP                 | (X)HTML                                                        | Yes      | PHP Bindings to Sundown.
| [taufik-nurrohman/markdown]  | PHP                 | AST, (X)HTML                                                   | Yes      | A Markdown parser that support Markdown Extra syntax, plus image and table caption syntax.
| [Hoep]                       | Python              | (X)HTML                                                        | Yes      | A Python binding to Hoedown.
| [Python-Discount]            | Python              | (X)HTML                                                        | Yes      | A Python binding to Discount.
| [python-hoedown]             | Python              | (X)HTML                                                        | Yes      | A Python binding to Hoedown.
| [Python-Markdown2]           | Python              | (X)HTML                                                        | Yes      | A direct port of markdown.pl to Python.
| [Misaka]                     | Python 2 & 3        | (X)HTML                                                        | Yes      | A Python binding for Sundown.
| [Python-Markdown]            | Python 2 & 3        | (X)HTML                                                        | Yes      | A Python implementation with extensions.
| [Mistune]                    | Python 2, 3, & pypy | (X)HTML                                                        | Yes      | A Python port of Marked.
| [BlueCloth]                  | Ruby                | (X)HTML                                                        | Yes      | A Ruby binding to Discount.
| [BlueFeather]                | Ruby                | ?                                                              | ?        | A pure Ruby implementation.
| [ffi-sundown]                | Ruby                | (X)HTML                                                        | ?        | A Ruby FFI binding to Sundown.
| [kramdown]                   | Ruby                | (X)HTML, LaTeX, kramdown's superset of Markdown, PDF via Latex | Yes      | A pure Ruby superset implementation. Also accepts input in HTML.
| [Maruku]                     | Ruby                | (X)HTML                                                        | Yes      | A pure Ruby superset implementation.
| [RDiscount]                  | Ruby                | (X)HTML                                                        | Yes      | A Ruby binding to Discount.
| [Redcarpet]                  | Ruby                | (X)HTML                                                        | Yes      | A Ruby binding to Sundown.
| [Actuarius]                  | Scala               | (X)HTML                                                        | No?      | A pure Scala implementation.
| [Knockoff]                   | Scala               | (X)HTML                                                        | No?      | A pure Scala implementation.
| [Laika]                      | Scala               | (X)HTML                                                        | No       | A pure Scala implementation. Also supports reStructuredText
| [Pulldown-cmark]             | Rust                | (X)HTML                                                        | Yes      | A pull parser for CommonMark, written in Rust - coming with a simple command-line tool as well as a library.
| [tcllib markdown]            | Tcl                 | (X)HTML                                                        | Yes      | A pure Tcl implementation supporting the original markdown, extended with fenced code and pipe tables.

[Actuarius]: https://github.com/chenkelmann/actuarius
[Blackfriday]: https://github.com/russross/blackfriday
[BlueCloth]: http://deveiate.org/projects/BlueCloth
[BlueFeather]: http://ruby.morphball.net/bluefeather/index_en.html
[cebe/markdown]: https://github.com/cebe/markdown/#readme
[CocoaMarkdown]: https://github.com/bensyverson/CocoaMarkdown
[CommonMark.jl]: https://github.com/MichaelHatherly/CommonMark.jl
[Discount]: http://www.pell.portland.or.us/~orc/Code/discount/
[ffi-sundown]: https://github.com/postmodern/ffi-sundown
[fork]: https://github.com/danielpunkass/peg-multimarkdown
[GHMarkdownParser]: https://github.com/OliverLetterer/GHMarkdownParser
[Goldmark]: https://github.com/yuin/goldmark
[Goskirt]: https://github.com/madari/goskirt
[Hoedown]: https://github.com/hoedown/hoedown
[Hoep]: https://github.com/Anomareh/Hoep
[Knockoff]: http://tristanjuricek.com/knockoff/
[kramdown]: https://kramdown.gettalong.org/
[Laika]: http://planet42.github.io/Laika/
[libpandoc]: https://github.com/toyvo/libpandoc
[Lowdown]: http://wiki.call-cc.org/eggref/4/lowdown
[lua-discount]: http://asbradbury.org/projects/lua-discount/
[lunamark]: http://jgm.github.com/lunamark/
[Lute]: https://github.com/88250/lute
[markdown-clj]: https://github.com/yogthos/markdown-clj
[markdown-js]: https://github.com/evilstreak/markdown-js
[markdown-to-jsx]: https://github.com/quantizor/markdown-to-jsx
[markdown-oo-php]: https://github.com/garygolden/markdown-oo-php
[markdown.bash]: https://github.com/chadbraunduin/markdown.bash
[markdown.lua]: http://luaforge.net/projects/markdown/
[markdown.pl]: http://daringfireball.com/markdown
[markdown]: https://github.com/masak/markdown
[markdown4j]: http://code.google.com/p/markdown4j/
[MarkdownDeep]: http://www.toptensoftware.com/markdowndeep/
[MarkdownJ]: http://code.google.com/p/markdownj/
[MarkdownPapers]: http://markdown.tautua.org/
[MarkdownSharp]: http://code.google.com/p/markdownsharp
[marked]: https://github.com/chjj/marked
[MarkitJS]: https://github.com/ozboware/markitJS
[Maruku]: https://github.com/bhollis/maruku
[md2html.awk]: https://bitbucket.org/yiyus/md2html.awk
[Misaka]: http://misaka.61924.nl/
[Mistune]: http://mistune.readthedocs.org/en/latest/
[MMMarkdown]: https://github.com/mdiep/MMMarkdown
[MoonShine]: https://github.com/brandonc/moonshine
[MultiMarkdown]: http://fletcherpenney.net/multimarkdown/
[node-discount]: https://github.com/visionmedia/node-discount
[node-markdown]: https://github.com/andris9/node-markdown
[node-multimarkdown]: https://github.com/dtjm/node-multimarkdown
[OMD]: https://github.com/pw374/omd
[Pandoc]: http://johnmacfarlane.net/pandoc/
[Parsedown Extra]: https://github.com/erusev/parsedown-extra
[Parsedown]: http://parsedown.org/
[peg-markdown]: https://github.com/jgm/peg-markdown
[peg-multimarkdown]: https://github.com/dtjm/peg-multimarkdown
[pegdown]: https://github.com/sirthias/pegdown
[PHP Markdown Extra]: http://michelf.ca/projects/php-markdown/extra/
[PHP Markdown]: http://michelf.ca/projects/php-markdown/
[PHP-Sundown]: https://github.com/chobie/php-sundown
[Pulldown-cmark]: https://github.com/raphlinus/pulldown-cmark
[Python-Discount]: https://github.com/trapeze/python-discount
[python-hoedown]: https://github.com/hhatto/python-hoedown
[Python-Markdown]: http://packages.python.org/Markdown/
[Python-Markdown2]: https://github.com/trentm/python-markdown2
[RDiscount]: https://github.com/rtomayko/rdiscount
[Redcarpet]: https://github.com/vmg/redcarpet
[remark]: https://github.com/remarkjs/remark
[RoboSkirt]: https://github.com/benmills/robotskirt
[Showdown]: https://github.com/coreyti/showdown
[Sundown HS]: https://github.com/bitonic/sundown
[Sundown.net]: https://github.com/txdv/sundown.net
[Sundown]: https://github.com/vmg/sundown
[taufik-nurrohman/markdown]: https://github.com/taufik-nurrohman/markdown
[tcllib markdown]: https://core.tcl-lang.org/tcllib/doc/trunk/embedded/md/tcllib/files/modules/markdown/markdown.md
[text-markdown]: https://github.com/bobtfish/text-markdown
[texts.js]: https://github.com/sheremetyev/texts.js
[Txtmark]: https://github.com/rjeschke/txtmark
[upskirt.go]: https://github.com/buu700/upskirt.go