## What are all these files?
LaTeX uses several different types of files to generate a beautiful looking document. 
* `.tex` _("tech" file)_ This is the heart of your paper. All content, titles, sections, and tables live here.
* `.cls` _("class" file)_ These are the formatting rules LaTeX uses to place text and choose fonts, et cetera. Normally, this file will not need to be changed. If it ain't broke, don't fix it!
* `.bib` of `.bibtex` _("bib tech" file)_ This is a configuration file that contains all the information used to generate your references and bibliography. You define a reference type and define keywords that contain the reference's information. Most scientific and technical papers provide citations in BibTeX formats. Use [BibMe](http://www.bibme.org/bibtex) to automatically generate BibTeX code for your references. A complete list of BibTeX types and examples of their uses can be found [here](https://verbosus.com/bibtex-style-examples.html).
* LaTeX generates a number of other temporary files when it converts your `.TeX` file into a `.PDF` document. If you are using the Atom text editor on Windows, you can clear these files with the shortcut `ctrl+alt+c` (this shortcut may be found and changed in the settings of the `latex` Atom package).

## Where do I start?
1. [Download the template!](https://github.com/RIT-Space-Exploration/SPEX-Standard-Proposal/releases)
2. Open the `.tex` file. Read the comments!
3. Replace the sample content with your own.
4. Compile the document (`ctrl+alt+b`)
5. Rinse and repeat.

## What are LaTeX packages?