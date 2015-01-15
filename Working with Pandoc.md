
## About pandoc

[Pandoc](http://johnmacfarlane.net/pandoc/) is a free software, released by John MacFarlane under the [GNU General Public License](http://www.gnu.org/copyleft/gpl.html), that converts files from one [markup format](http://en.wikipedia.org/wiki/Markup_language) into another.  Pandoc supports conversions between a tremendous variety of formats, including markdown, reStructuredText, textile, HTML, DocBook, LaTeX, MediaWiki markup, TWiki markup, OPML, Emacs Org-Mode, Txt2Tags, Microsoft Word docx, EPUB, and Haddock markup:


**Pandoc-supported Conversions:**
![](http://johnmacfarlane.net/pandoc/diagram.png)

For more information, check out the [pandoc project website](http://pandoc.org/).


## Installing pandoc

Installing pandoc is straightforward:

**Windows**

Windows users can utilize a package installer, available from [pandoc’s download page](https://github.com/jgm/pandoc/releases). To produce PDF output, you’ll also need to install LaTeX. Pandoc recommends [MiKTeX](http://miktex.org/).

**Mac OS X**

Mac OSX users can also install pandoc via a package installer from [pandoc’s download page](https://github.com/jgm/pandoc/releases). If you later want to uninstall the package, you can do so by downloading [this script](https://raw.githubusercontent.com/jgm/pandoc/master/osx/uninstall-pandoc.pl) and running it from your terminal with `perl uninstall-pandoc.pl`.

For PDF output, you’ll also need LaTeX. Because a full MacTeX installation takes more than a gigabyte of disk space, Pandoc recommends installing [BasicTeX](http://www.tug.org/mactex/morepackages.html) (64M), and using the `tlmgr` tool to install additional packages as needed. If you get errors warning of fonts not found, try:

`tlmgr install collection-fontsrecommended`


**Linux**

For 64-bit Debian and Ubuntu, pandoc provides package installer via their [download page](https://github.com/jgm/pandoc/releases). This will install the pandoc and pandoc-citeproc executables and man pages. Users of other Linux flavors can check if installation is possible using your package manager. Pandoc is in the Debian, Ubuntu, Slackware, Arch, Fedora, NiXOS, and gentoo repositories. Note, however, that versions in the repositories are often old. so you may be better off just installing from source. Check out [pandoc's installation instructions](http://pandoc.org/installing.html) for details

For PDF output, you’ll need LaTeX. Pandoc recommends installing [TeX Live](http://www.tug.org/texlive/)


## Using pandoc

**PLEASE NOTE** : This section is intended as a 'quick-and-dirty' CCCS reference for using pandoc to implement a few of the basic conversions that we run most often. The [pandoc website](http://pandoc.org/) provides comprehensive usage instructions and examples, including a great ['Getting Started'](http://johnmacfarlane.net/pandoc/getting-started.html) page to help users who are not familiar with command line operations to understand how to navigate around your file system and to execute basic pandoc commands.  Their ['User's Guide'](http://johnmacfarlane.net/pandoc/README.html) elaborates detailed usage information and instructions.  Please refer to the official pandoc documentation if you wish to run  specific (or complicated) conversions that are not addressed here.

### Understanding and Implementing Basic Conversion Operations

#### Accessing the command line

Pandoc is a [command-line](http://en.wikipedia.org/wiki/Command-line_interface) tool; there is no [graphical user interface](http://en.wikipedia.org/wiki/Graphical_user_interface). In other words, to use pandoc, you need to work through a [terminal interface](http://en.wikipedia.org/wiki/Command-line_interface) [or ['virtual console'](http://en.wikipedia.org/wiki/Virtual_console)].

**Deploying the terminal in Windows:**

Windows users can use either the classic command prompt or the more modern PowerShell terminal. If you use Windows in desktop mode, you can access the your terminal by typing either `cmd` or `powershell` into the Start menu's 'search' tool and double click the application icon to run it.

**Deploying the terminal in Mac OSX:**

On OS X, the 'Terminal' application can be found in `/Applications/Utilities`. You can access the terminal via the 'Finder' window, navigating first to 'Applications' and then to 'Utilities'. Once again, double click the 'Terminal' icon to run it.

**Deploying the terminal in Linux:**

Most Linux users will be comfortable launching the terminal application. For those who are not, accessing your terminal will vary according to your distro. Usually, you can launch it using key command such as `ctrl+alt+t` (or something close to it). To find the terminal via your GUI, try clicking the 'start' icon for your distro and entering `terminal` into the field.

#### Basic operations

Working with pandoc is accomplished by entering commands into the terminal. 

**Verifying your installation**

To start, let’s verify that pandoc is installed by issuing the following command:

`pandoc --version`

You should see a message telling you which version of pandoc is installed, and giving you some additional information.

**Converting a file**

Basic conversion requires only specifying a 'source' file and an 'output' file.

        pandoc -s input.txt -o output.html


[NOTE: If  no  input-file  is specified, input is read from `stdin`. If multiple input files are given, pandoc  will  concatenate  them  all (with blank lines between them) before parsing. Output goes to `stdout` by default.]

The  format  of  the input and output can be specified explicitly using command-line options.  The input format  can  be  specified  using  the `-r` / `--read`  or `-f` / `--from`  options, the output format using the `-w` / `--write`  or `-t` / `--to` options.  Thus, to convert hello.txt from markdown to LaTeX, you could type:

        pandoc -f markdown -t latex hello.txt

To convert hello.html from html to markdown:

        pandoc -f html -t markdown hello.html

If the input or output format is not specified explicitly, pandoc  will attempt  to  guess it from the extensions of the input and output file‐names.  Thus, for example,

        pandoc -o hello.tex hello.txt

will convert hello.txt from markdown to LaTeX.  If no  output  file  is specified  (so  that  output  goes  to stdout), or if the output file's extension is unknown, the output format will default to  HTML.   If  no input  file  is  specified  (so that input comes from stdin), or if the input files' extensions are unknown, the input format will  be  assumed to be markdown unless explicitly specified.

Pandoc uses the UTF-8 character encoding for both input and output.  If
your local character encoding is not UTF-8, you should pipe  input  and
utput through iconv:

        iconv -t utf-8 input.txt | pandoc | iconv -f utf-8


===

`pandoc test1.md -f markdown -t html -s -o test1.html`


#### Options

The following 'General Options' should cover most use cases. A more comprehensive list of options is available via the [pandoc 'User's Guide'](http://johnmacfarlane.net/pandoc/README.html)

**General Options**

`-f FORMAT, -r FORMAT, --from=FORMAT, --read=FORMAT`

Specify input format. FORMAT can be native (native Haskell), json (JSON version of native AST), markdown (pandoc’s extended markdown), markdown_strict (original unextended markdown), markdown_phpextra (PHP Markdown Extra extended markdown), markdown_github (github extended markdown), textile (Textile), rst (reStructuredText), html (HTML), docbook (DocBook), t2t (txt2tags), docx (docx), epub (EPUB), opml (OPML), org (Emacs Org-mode), mediawiki (MediaWiki markup), twiki (TWiki markup), haddock (Haddock markup), or latex (LaTeX). If +lhs is appended to markdown, rst, latex, or html, the input will be treated as literate Haskell source: see Literate Haskell support, below. Markdown syntax extensions can be individually enabled or disabled by appending +EXTENSION or -EXTENSION to the format name. So, for example, markdown_strict+footnotes+definition_lists is strict markdown with footnotes and definition lists enabled, and markdown-pipe_tables+hard_line_breaks is pandoc’s markdown without pipe tables and with hard line breaks. See Pandoc’s markdown, below, for a list of extensions and their names.

`-t FORMAT, -w FORMAT, --to=FORMAT, --write=FORMAT`

Specify output format. FORMAT can be native (native Haskell), json (JSON version of native AST), plain (plain text), markdown (pandoc’s extended markdown), markdown_strict (original unextended markdown), markdown_phpextra (PHP Markdown extra extended markdown), markdown_github (github extended markdown), rst (reStructuredText), html (XHTML 1), html5 (HTML 5), latex (LaTeX), beamer (LaTeX beamer slide show), context (ConTeXt), man (groff man), mediawiki (MediaWiki markup), dokuwiki (DokuWiki markup), textile (Textile), org (Emacs Org-Mode), texinfo (GNU Texinfo), opml (OPML), docbook (DocBook), opendocument (OpenDocument), odt (OpenOffice text document), docx (Word docx), haddock (Haddock markup), rtf (rich text format), epub (EPUB v2 book), epub3 (EPUB v3), fb2 (FictionBook2 e-book), asciidoc (AsciiDoc), icml (InDesign ICML), slidy (Slidy HTML and javascript slide show), slideous (Slideous HTML and javascript slide show), dzslides (DZSlides HTML5 + javascript slide show), revealjs (reveal.js HTML5 + javascript slide show), s5 (S5 HTML and javascript slide show), or the path of a custom lua writer (see Custom writers, below). Note that odt, epub, and epub3 output will not be directed to stdout; an output filename must be specified using the -o/--output option. If +lhs is appended to markdown, rst, latex, beamer, html, or html5, the output will be rendered as literate Haskell source: see Literate Haskell support, below. Markdown syntax extensions can be individually enabled or disabled by appending +EXTENSION or -EXTENSION to the format name, as described above under -f.

`-o FILE, --output=FILE`

Write output to FILE instead of stdout. If FILE is -, output will go to stdout. (Exception: if the output format is odt, docx, epub, or epub3, output to stdout is disabled.)

`--data-dir=DIRECTORY`

Specify the user data directory to search for pandoc data files. If this option is not specified, the default user data directory will be used. This is

        $HOME/.pandoc

in unix,

        C:\Documents And Settings\USERNAME\Application Data\pandoc

in Windows XP, and

        C:\Users\USERNAME\AppData\Roaming\pandoc

in Windows 7. (You can find the default user data directory on your system by looking at the output of pandoc --version.) A reference.odt, reference.docx, default.csl, epub.css, templates, slidy, slideous, or s5 directory placed in this directory will override pandoc’s normal defaults.

`-v, --version`

Print version.

`-h, --help`

Show usage message.


