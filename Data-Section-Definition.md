> Following describes Advanced Comic Book Format specifications. Current released version is 1.1, proposed changes for version 1.2 are highlighted. _**/new in 1.2/**_

Data section contains a list of binary data. Currently only images are used but different kind of binary data may be put in here.

# Binary
Binary element contains binary data (images, fonts or possibly other binary data) converted to BASE64.

_Occurrence_: mandatory, at least one binary element must be present

Binary element has two mandatory attributes: _**id**_ and _**content-type**_. Id uniquely defines particular element (usually image file-name). Content-type indicates the Internet media type of the element content, consisting of a type and subtype.

```
 <data>
   <binary id="cover.jpg" content-type="image/jpeg">BASE64string</binary>
   <binary id="DejaVuSans.ttf" content-type="application/font-sfnt">BASE64string</binary>
 </data>
```