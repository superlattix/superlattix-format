# Superlattix Model File Format

This repository holds the definitions of the Superlattix model format and example model files in that format.


## The editor

[Superlattix](https://superlattix.com) is a commercial editor for sketching 3D models. It is designed for quick sketching and currently runs in a web browser. Unlike most CAD tools, it doesn't require exact dimensions: you sketch freely, and the model records what you draw.


## The model file

The editor saves each model as an XML file. The file is written for software: every element is stored with its position, orientation in space (direction) and size in a shared 3D frame. Scripts and AI agents can read, modify and create models without the editor.

Positions, directions and sizes are exact values in model units. Model units have no fixed physical size, so a script can convert them to nanometres or any other unit at a scale the user chooses. Elements are not constrained to one another, however, so a structure as a whole may not be dimensionally accurate – layers may overlap or leave gaps.

To see a model, download the file and open it from disk in the [editor](https://editor.superlattix.com). Opening files is free and needs no sign-in. The editor also works as an inspector: change a file with a script, open it, check the result, and repeat.


## The structure of this repo

```
superlattix-format/
├── README.md              this file
├── LICENSE.md             which licence covers which part of the repo
├── CHANGELOG.md           every change to the schema and the convention
├── ROADMAP.md             a sequence of next steps, open to change
├── schema/                the XSD for each schema version
│   ├── LICENSE            CC0 1.0
│   └── v2.1.xsd
├── spec/                  the serialisation convention, one folder per version
│   ├── LICENSE            CC BY 4.0
│   └── 2.1.9/
│       └── CONVENTION.md  what each field means
└── examples/              model files and their thumbnails
    ├── LICENSE            CC0 1.0
    └── README.md          a list of models with thumbnails and links to their XML files
```

Planned additions, such as scripts that work with the format, are listed in [ROADMAP.md](/ROADMAP.md).

The XSD (XML Schema Definition) file defines the container, and the serialisation convention (`CONVENTION.md`) defines what the values mean. The XML model file needs to satisfy both to be read correctly.

To check an XML model file against the schema:

```sh
xmllint --noout --schema schema/v2.1.xsd examples/ciss-filter.xml
```


## Status

The current version is **schema 2.1, convention 2.1.9**, as stated at [superlattix.com/schema](https://superlattix.com/schema/). The original XSD is at `https://superlattix.com/schema/v2.1.xsd`, and the copy in `schema/` is identical.

The schema and the convention are provisional and may change between versions. Every change is recorded in [CHANGELOG.md](/CHANGELOG.md). A file valid under one version may be read differently by a later one. See also the [Terms of Service, Section 7](https://superlattix.com/pages/terms.html), for how the editor treats files.


## Licences

Different materials in this repository carry different licences. The specification is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and the XSD, the example models and any thumbnails stored in this repository under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

[LICENSE.md](/LICENSE.md) lists which licence covers each part of the repository.

Models you create with the Superlattix editor are yours, and none of these licences applies to them. See the [Terms of Service, Section 6](https://superlattix.com/pages/terms.html).

Any thumbnails loaded from superlattix.com are not part of this repository; the [Terms of Service](https://superlattix.com/pages/terms.html) cover them.
