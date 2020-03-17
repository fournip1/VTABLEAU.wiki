# Why this set of tools?
I designed this set of tools in order to make a mixed use of Latex and Gimp with a graphical tab in the context of remote teaching.
It allows me to follow this workflow:
* I type a one-page latex corresponding to a virtual board
* At any moment, I upload it to gimp by pressing a single button
* I annotate the document with my graphical tab
* I modify the Latex document, re upload it without loosing my annotations
* Before erasing the board, I export it as a png document (for web publishing for instance) or as a pdf document

# How does it work?
_exportdocpdf_ exports the document you are working on as a pdf file, placed in the _directory_ folder. When you run the procedure it pops-up a window that allows you to modify the prefix of the file, which is by default _tableau__. A timestamp is automatically added as a suffix. The path of the directory is permanently stored in the _directory_ variable. You should modify it so that is fits to your current environment.
_chargerdoctravail_ automatically upload the pdf document you are working on. The path of the pdf is permanently stored in the _filename_ variable. Therefore, you should modify this variable to fit your needs.
_sauverdoctravail.py_ exports the document you are working on as a png file. Once again, please modify the _filename_ variable according to your need.

# How to set this up?
1. The files ending with .py should be placed in your personal plug-ins folder located in your Gimp directory.
2. In theses scripts, you should modify the "filename" and "directory" variables in order to fit to your local environment (please see the above paragraph)
3. In case you have a wacom tab, you may edit and run the configure_wacom.sh script according to your needs.
4. Open the doc_travail.tex file and edit it with your favorite latex editor and create the corresponding pdf.
5. Open the doc_travail.xcf file, check that new entries are created in menu/File. These entries should be "exporter le pdf", "recharger le pdf", "sauver le tableau"




