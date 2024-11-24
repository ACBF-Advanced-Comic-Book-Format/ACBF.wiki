> Following describes Advanced Comic Book Format specifications. Current released version is 1.1, proposed changes for version 1.2 are highlighted. _**/new in 1.2/**_

# High Level Document Structure
ACBF is an extension of XML version 1.0. The entire document is enclosed in <ACBF> element and uses just its own ACBF namespace.

Meta-data section contains the generic information about the comic book (title, author, publish date etc.) as well as publishing information (publisher, publish date) and information about particular ACBF document (document author, creation date …).

Body section contains the comic book content, including definition of pages, frames, (links to) images and text layers with translations.

It is possible to add stylesheet definition for elements used in the document, i.e. to use different fonts, font styles, text colors ...

At the end of the document in the data section there are <binary> elements where all images and other binary data used in the entire document may be stored. These images are converted to BASE64.

```
<?xml version="1.0" encoding="utf-8"?>
<?xml-stylesheet type="text/css" href="default.css"?>
<ACBF xmlns="http://www.acbf.info/xml/acbf/1.1">
 <meta-data>
  <book-info>
    ...
  </book-info>
  <publish-info>
    ...
  </publish-info>
  <document-info>
   ...
  </document-info>
 </meta-data>
 <body>
  <page>
   <title lang="en">Chapter 1: How it All Began</title>
   <image href="#page1.jpg"/>
   <text-layer lang="en">
    ...
   </text-layer>
   <frame points="10,75 650,137 650,562 10,562"/>
  </page>
 </body>
 <references></references>
 <data>
   <binary id="page1.jpg" content-type="image/jpeg">BASE64string</binary>
 </data>
</ACBF>
```

# Meta-data Section Definition
Main article: [[Meta-data Section Definition]]

Meta-data section contains <book-info>, <publish-info> and <document-info> sections, which describe book metadata (such as title, author, genre ...), publishing information (publisher, publish date ...) and acbf document metadata (creator, date of creation, document version ...).

# Body Section Definition
Main article: [[Body Section Definition]]

Body section contains the definition of individual comic book pages, text layers and frames(panels) inside those pages.

# Data Section Definition
Main article: [[Data Section Definition]]

Data section contains list of binary data. Currently only images are used but different kind of binary data may be put in here.

# Stylesheet Declaration
Main article: [[Stylesheet Declaration]]

Stylesheet declaration can be specified using link to external css document or inside a <style> element. If no styles are defined as part of the document viewer application will render text layers with its defined own default styles.

# References Section Definition
Main article: [[References Section Definition]]

References section contains list of references that occurred inside the main document body. This section is optional.

# Embedding ACBF files and compatibility with popular comic book formats
As was stated earlier, binary objects (images and possibly other data) can be embedded directly into ACBF document (converted to BASE64) or they can be referenced externaly (e.g. files on disk).

While ACBF specifications do not directly define any container to which insert all those related files it is still possible to insert all files into ZIP archive container or some other format with similar capabilities. This way users can create archive files (CBZ, CBR ...) that are compatible with common comic book readers that work with those popular formats. Note that image names must be alphabeticaly sorted inside the archive in this case (not mandatory for pure ACBF files, but recommended anyway). Look at options listed below:

## Single ACBF file
Whole comic book is inside one file with .acbf extension. All binary data, in this case, are converted to BASE64 and stored inside ACBF document.

## ACBF file referencing external files
Comic book consists of .acbf file and multiple other binary files which are referenced from inside .acbf.

## ACBF file embedded into archive
ACBF document (.acbf) as well as all binary files which may be referenced are compressed into an archive (CBZ, CBR, CB7 ...)

Application capable of reading included .acbf file can provide their users with additional options like showing all kinds of comic book meta-data, browsing comics zoomed on frames, showing translations etc. while comic book archive can still be read by applications not capable of reading ACBF metadata.
