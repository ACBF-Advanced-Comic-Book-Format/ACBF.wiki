> Following describes Advanced Comic Book Format specifications. Current released version is 1.1, proposed changes for version 1.2 are highlighted. _**/new in 1.2/**_

References section contains list of references that occurred inside the main document body. This section is optional.

# Reference
Defines particular reference.

_Occurrence_: mandatory

It has one mandatory attribute _**id**_ which uniquely identifies this reference in the document.

Can have an attribute _**lang**_ _**/new in 1.2/**_ which defines language used in order to differentiate between selected text-layers. The value is ISO 639-1 language code.

```
  <references>
    <reference id="ref_001" lang="en">
      <p>...</p>
    </reference>
    <reference id="ref_001" lang="sk">
      <p>...</p>
    </reference>
    ...
  </references>
```

## P
Reference contains paragraphs.

_Occurrence_: mandatory, at least one paragraph must be defined

P element can have several child elements (see definition of P element under text-area in body specs).