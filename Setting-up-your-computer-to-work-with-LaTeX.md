## Do I need to install anything on my computer to use LaTeX?
### Short answer, no. 
* To edit LaTeX code and generate PDFs from your web browser, use [ShareLaTeX.com](https://www.sharelatex.com) or [Overleaf](https://www.overleaf.com/).
* If you are using a Mac or Linux operating system, you just need a text editor and can skip to step 2 below.

### Long answer, **it depends**. 
Installing a LaTeX compiler to your personal computer not only allows you to save and edit TeX files without an internet connection, but it also gives you full control over your document and its associated files. This method is required in order to use version control such as GitHub. While this is not necessary, for individual or group SPEX projects it is preferred.

## 1. **Install a TeX compiler.**  
You need to give your computer the tools to convert the `.TeX` files to useful documents. Like many other free & open source software, many flavors of LaTeX exist. [More LaTeX distributions may be downloaded and installed from here](http://www.tug.org/interest.html#free).

Install one of the following:
* [TeXlive](http://www.tug.org/texlive/) (recommended) for use with Windows, MacOSX, or GNU/Linux. Long install times but downloads all packages so you can use it offline.
    * __Pro Tip__: To shorten download times, run the [Advanced Installer](https://www.tug.org/texlive/doc/texlive-common/install-lnx-main.png) and choose the _basic_ scheme. [More documentation here. See Section 3.2.2](https://www.tug.org/texlive/doc/texlive-en/texlive-en.pdf)
* [MiKTeX](https://miktex.org/download) for use with Windows, MacOS10 or higher, or GNU/Linux. Faster and lighter install because it downloads packages on the fly. To use new packages, you'll need an internet connection.

## 2. **Configure a TeX editor.**  
How you edit your TeX files comes down to personal preference. After a TeX compiler has been installed (as it should be if you followed step 1), you will be able to edit your files and generate beautifully formatted documents. Each editor has has its own specific usages and configurations, use whatever is best for you and the outcome will be the same. 
 
[Phil](https://github.com/runphilrun)'s recommended setup is outlined below.  
### 2.1. **Install [Atom](https://atom.io/)**
### 2.2. **Install Atom packages for LaTeX**
* latex *by thomasjo*
* language-latex *by area*
* linter-chktex *by nscaife*
* pdf-view *by izuzak*
* autocomplete-bibtex *by apcshields*

Install these packages using the built-in tool via `Settings > Install`. Compile your document using the shortcut `ctrl+alt+b`.