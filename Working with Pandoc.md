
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

---

NOTE: This information is adapted from [pandoc's installation instructions](http://pandoc.org/installing.html).

## Using pandoc
