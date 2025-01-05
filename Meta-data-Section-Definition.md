> Following describes Advanced Comic Book Format specifications. Current released version is 1.1, proposed changes for version 1.2 are highlighted. _**/new in 1.2/**_

Meta-data section in ACBF XML structure contains <book-info>, <publish-info> and <document-info> sections, which describe book metadata (such as title, author, genre ...), publishing information (publisher, publish date ...) and metadata related to acbf document itself (creator, date of creation, document version ...).

# Book-info section
This section describes elements and their attributes present inside the <book-info> element.
```
  <book-info>
    <author>...</author>
    <book-title>...</book-title>
    <genre>...</genre>
    <annotation>...</annotation>
    <keywords></keywords>
    <coverpage>...</coverpage>
    <languages>...</languages>
    <sequence>...</sequence>
    <databaseref>...</databaseref>
    <content-rating>...</content-rating>
    <reading-direction>...</reading-direction>
  </book-info>
```
## Author
Defines author of particular comic book.

_Occurence_: mandatory, can occur more than once in case there are more authors of particular comic book. 

It has an optional attribute _**activity**_, which defines activity that particular author carried out on the comic book. Following is a list of allowed values:

* Writer (story was written by)
* Adapter (in case the comic book story is adaptation of story written by someone else)
* Artist (art was drawn by)
* Penciller (penciller, inker, colorist and leterrer attribute value may be used in case art was created in collaboration by a group of different artists)
* Inker
* Colorist
* Letterer (in case texts are handwritten)
* CoverArtist (created comic book cover)
* Photographer
* Editor
* Assistant Editor
* Translator
* Designer _**/new in 1.2/**_
* Other

Another optional attribute _**lang**_ defines the language into which particular author (translator) translated the comic book. It may be used in element describing writer, letterer as well.

This element has 6 child elements: <first-name>, <middle-name>, <last-name>, <nickname>, <home-page> and <email>. Author element must contain either <first-name> and <last-name> or just <nickname>. Other elements are in both allowed cases optional. 

```
  <author activity=“Writer“>
    <first-name>...</first-name>
    <middle-name>...</middle-name>
    <last-name>...</last-name>
    <nickname>...</nickname>
    <home-page>...</home-page>
    <email>...</email>
  </author>
```

## Book-title
Contains title of the comic book. Has one optional attribute _**lang**_.

_Occurence_: optional, in case book title is not provided, it can be generated from `<sequence type="document">` as title + started_in + value (i.e. "_Cory Doctorow's Futuristic Tales of the Here and Now (2012) #3_") _**/new in 1.2/**_

```
  <book-title lang="sk">Craphound</book-title>
```

## Genre
Comic book genre.

_Occurence_: optional, can occur more than once

Optional attribute **_match_** defines the match percentage to that particular genre. Total does not need add up to 100%.
```
  <genre match=“70“>science_fiction</genre>
  <genre match=“40“>humor</genre>
```

Following is the list of comic book genres defined by ACBF:

* adult
* adventure
* alternative (abstract, underground ...)
* artbook **_/new in 1.2/_**
* biography (biographical comics)
* caricature
* children
* computer (computers related)
* crime
* education (education and science)
* fantasy
* history (historical comics)
* horror
* humor
* manga
* military (war ...)
* mystery
* non-fiction
* politics
* real_life
* religion
* romance
* science_fiction
* sports
* superhero (e.g. Superman, Spiderman … or Super Villains)
* western
* other

## Characters
List of (main) characters that appear in the comic book.

_Occurrence_: optional

Contains one or more child elements `<name>`
```
  <characters>
    <name>...</name>
  </characters>
```

## Teams **_/new in 1.2/_**
List of teams that appear in the comic book.

_Occurrence_: optional

Contains one or more child elements `<name>`
```
  <teams>
    <name>...</name>
  </teams>
```

## Locations **_/new in 1.2/_**
List of (main) locations that appear in the comic book.

_Occurrence_: optional

Contains one or more child elements `<name>`
```
  <locations>
    <name>...</name>
  </locations>
```

## Annotation
Annotation or short summary describing the comic book.

_Occurence_: optional, occurs once per each language used

It has one optional attribute **_lang_**, which defines language in which the annotation is written.

It contains one mandatory child paragraph element, that can occur more than once inside this element.
```
  <annotation lang="en">
    <p>...</p>
  </annotation>
```

## Keywords
Keywords related to this comic book intended for use by search engines. It is supposed to be a comma delimited list.

_Occurence_: optional

Can have one optional attribute **_lang_** to define language in which the keywords are.
```
  <keywords lang=“en“>...</keywords>
```

## Coverpage
Comic book cover.

_Occurence_: mandatory

Has one mandatory child element `<image>` which references binary image. For detailed description of href attribute see `<image>` element description in body section.

Text layers, frames and jump objects can be defined on coverpage as well. For detailed description see description of `<text-layer>`, `<frame>`, `<jump>` elements in Body Section Definition.
```
  <coverpage>
    <image href="#cover.jpg"/>
    <frame points="0,0 388,0 388,155 0,155"/>
    <frame points="0,144 388,144 388,600 0,600"/>
  </coverpage>
```

## Languages
Lists all translations available in ACBF document. This may be transalations of metadata elements as well as text layer defined in `<body>`.
One ACBF document can contain multiple translations. Translated elements are defined with _**lang**_ attribute.

_Occurence_: optional

Contains at least one <text-layer> element.
```
  <languages>
    <text-layer lang="en" show="false" original="true"/>
  </languages>
```
### Text-layer
Defines a translation that is present in the ACBF document.

_Occurence_: optional

Text-layer element has one mandatory attribute _**lang**_ which defines the language used in particular text-layer. This attribute is language identificator of that text-layer and matches related `<text-layer>` elements from `<body>` section as well as translated meta data.

Text-layer element has optional attribute called _**show**_ which defines if particular text-layer is drawn over the background image. Available values are either true or false (default is true). If show attribute is defined as False text-layer is not drawn over the background image but particular `<text-area>` may be shown to the user when requested. This is useful when background image contains lettering but in particular cases on smaller displays some texts would not be readable. In those cases viewer application can display those texts after some user interaction (e.g. clicking on particular text-area pop ups the dialog window with the text message). _**/this attribute will be deprecated in 1.2/**_

Text-layer element has optional attribute called _**original**_ which defines if particular language is the original untranslated language of the comic book. **_/new in 1.2/_**

## Sequence
Contains the sequence and value (usually a number) if particular comic book is part of a series.

_Occurence_: optional, can occur more than once in case particular comic book is part of more series.

It has one mandatory attribute _**title**_ which is a title of the comic book serie this particular comic book is part of.

Optional attribute _**volume**_ defines volume number for this comic book.

Optional attribute _**lang**_ defines title language. **_/new in 1.2/_**

Optional attribute _**started_in**_ defines date when the serie started. **_/new in 1.2/_**

Optional attribute _**type**_ is used to distinguish different sequence types as one comic book can be part of multiple sequences. **_/new in 1.2/_**

Allowed values here are:
* document (defines sequence related to the document as a whole, i.e serie title for particular issues or volumes, collections)
* story (if a story can be followed in multiple books, issues)
* other

```
  <sequence title="Cory Doctorow's Futuristic Tales of the Here and Now" type="document" lang="en" started_in = "2012-09-14">3</sequence>
  <sequence title="Batman: The Brave and the Bold" type="document" lang="en" started_in = "2023-05-16" volume="2">3</sequence>
  <sequence title="Batman: The Winning Card" type="story" lang="en" started_in = "2023-05-16">Part 1</sequence>
  <sequence title="Stormwatch: Down with the Kings" type="story" lang="en" started_in = "2023-05-16">Part 1</sequence>
  <sequence title="Superman: Order of the Black Lamp" type="story" lang="en" started_in = "2023-05-16">Part 1</sequence>
  <sequence title="Top Selling Comic Books of 2023" type="other" lang="en">37</sequence>
```

## DatabaseRef
Contains reference to a record in a comic book database (such as for example Grand Comics Database).

_Occurance_: optional, can occur more than once

It has one mandatory attribute _**dbname**_. There si no definitive list of allowed values for this attribute but it is recommended that viewer software recognizes "GCD" as Grand Comics Database.

Apart from mandatory dbname, there's optional attribute _**type**_, which defines the reference type, e.g. URL, IssueID, SeriesID ...

Actual element value may be a URL, ID etc. pointing to a particular comic book, issue or series.
```
  <databaseref dbname="GCD" type="IssueID">276799</databaseref>
```

## Content-rating
Contains rating of the content of comic book, with regard to appropriateness for different age groups.

_Occurance_: optional, can occur more than once

It has one optional attribute type, which defines the rating system.
```
  <content-rating type="Marvel Rating System">T+</content-rating>
```

## Reading-direction _**/new in 1.2/**_
Contains reading direction in which comic book shoud be read. Allowed values are _**LTR**_ for left to right and _**RTL**_ for right to left reading. Reader application follows the order in which pages/frames are defined in ACBF document, however based on this value it can display progress bar and navigation buttons appropriately.

_Occurance_: optional, left to right direction is assumed in case it is missing
```
  <reading-direction>LTR</reading-direction>
```

# Publish-Info Section
This section describes elements and their attributes present inside the <publish-info> section.
```
  <publish-info>
    <publisher>...</publisher>
    <publish-date>...</publish-date>
    <city>...</city>
    <isbn>...</isbn>
    <license>...</license>
  </publish-info>
```

## Publisher
Name of the publisher.

_Occurence_: optional

Has one optional attribute _**imprint**_, which contains publisher imprint name. _**/new in 1.2/**_

```
    <publisher imprint="Vertigo Comics">DC</publisher>
```

## Publish-date
Date when the comic book was published.

_Occurence_: optional

Has one optional attribute _**value**_, which contains computer readable variant of the date in the ISO form YYYY-MM-DD.
```
  <publish-date value=“2010-12-01“>December 1st 2010</publish-date>
```

## Publishing-format _**/new in 1.2/**_
Publishing format of the comic.

```
  <publishing-format>Graphic Novel</publishing-format>
```

Following is the list of publishing formats defined by ACBF:

* Annual (an extra issue that corresponds with an ongoing series, providing story material in addition to the customary 12 issues per year of a monthly series and filling holes in a publishing schedule that are usually created when a fifth release day falls in a month)
* Collected Edition (TPB, Omnibus, Anthology ...)
* Graphic Novel (comic book containing longer story usually with chapters)
* One-Shot (short story not part of any series)
* Single Issue (issue is part of a series)
* Webcomic (comic published on the internet, such as on a website or a mobile app)
* Other

## City
City where this particular comic book was published.

_Occurence_: optional
```
  <city>Bratislava, Slovakia</city>
```

## ISBN
International Standard Book Number

_Occurence_: optional
```
  <isbn>978-3-16-148410-0</isbn>
```

## License
License under which particular ACBF document is published.

_Occurence_: optional, when no license specified common copyright applies.
```
  <license>Creative Commons Attribution 3.0 Unported License</license>
```

# Document-Info Section
This section describes elements and their attributes present inside the <document-info> section.
```
  <document-info>
    <author>...</author>
    <creation-date>...</creation-date>
    <source>...</source>
    <id>...</id>
    <version>...</version>
    <history>..</history>
  </document-info>
```

## Author
Defines author/creator of particular document in ACBF format. For more details see Author definition in Book-Info section. It is of the same type.

_Occurence_: optional, can occur more than once in case there are more authors.

## Creation-date
Date when this particular document was created. It is of the same type as publish-date from publish-info section.

_Occurence_: optional

Has one optional attribute _**value**_, which contains computer readable variant of the date in the ISO form YYYY-MM-DD.
```
  <creation-date value="2012-05-01">May 1st 2012</creation-date>
```

## Source
Document source, if this comic book is a derivate of or based on an existing comic book either in electronic format or published on paper. May contain URL or some other source description. Has one child element p, which defines individual paragraphs.

_Occurence_: optional
```
  <source>
    <p>...</p>
  </source>
```

## ID
Unique Document ID. Used for distinctly define ACBF documents for cataloguing purposes.

_Occurence_: optional

## Version
Document version.

_Occurence_: optional

## History
Contains document history.

_Occurence_: optional

Has one child element `<p>`, which defines individual paragraphs.
```
  <history>
    <p>v 1.0 – Initial Conversion</p>
    <p>v 1.1 – Corrected frames on page 3</p>
  </history>
```