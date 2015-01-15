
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

Working with pandoc is accomplished by entering commands into the terminal. To start, let’s verify that pandoc is installed by issuing the following command:

`pandoc --version`

and hit enter. You should see a message telling you which version of pandoc is installed, and giving you some additional information.


