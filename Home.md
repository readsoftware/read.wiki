# Introduction
Research Environment for Ancient Documents (READ) is an open source platform for epigraphic and manuscript research.  READ supports the transcription, research, understanding, analysis and publication of scholarly editions and studies of texts.

The defining innovation is an atomized data structure that represents a text using orthographic subunits (as opposed to lines or words). This structure elminates data duplication while supporting standard layers of textual analysis from the factual to the interpretive

READ provides facilities for linking images of an inscribed object with transcriptions, for handling multiple transcriptions of the same object in parallel, for linking original-language texts with translations, and for producing glossaries and paleographic charts.  The initial focus of READ development has been on supporting documents in South Asian writing systems, but the software is intended to be general and useable for documents from other scribal traditions. READ can be used offline on a scholar’s personal computer, or it can be installed on a server in a multi‐user setup. It uses PostgreSQL for storage, HTML/PHP/JavaScript for display and interaction and TEI P5 XML for export and import, allowing for integration of READ with existing TEI-based workflows.
Semi-automated workflows are designed to accelerate the preparation of text editions.

# Workflow Model
The following diagram shows the primary workflow for editing with READ:
![READ workflow diagram](https://github.com/readsoftware/dependencies/blob/master/wiki_images/Workflow.png)

The following diagram shows the core linking model for READ:
![Linking model](https://github.com/readsoftware/dependencies/blob/master/wiki_images/LinkingModel.png)

# READ Features
The following screenshots illustrate some of the functionality of READ.

#### Linking images to texts:
![Image-text linking](https://camo.githubusercontent.com/ae108e634859c343b0075701699e2faa6559a357/687474703a2f2f3133302e3232332e32392e3138342f73637265656e73686f74732f726561645f696d6167655f6c696e6b696e672e706e67)
(image by Andrea Schlosser) 

#### Linking texts to translations:
![Text-text linking](https://camo.githubusercontent.com/ec64990f7a46cd998263702e0f99726c356bc662/687474703a2f2f3133302e3232332e32392e3138342f73637265656e73686f74732f726561645f746578745f6c696e6b696e672e706e67)
(image by Andrea Schlosser) 

#### Creating glossaries for texts:
![Glossary](https://camo.githubusercontent.com/33fea00ee7798f0d7468917333df6fd615f088d4/687474703a2f2f3133302e3232332e32392e3138342f73637265656e73686f74732f726561645f676c6f73736172792e706e67)
(image by Andrea Schlosser) 

#### Creating paleography tables:
![Paleography](https://camo.githubusercontent.com/1e0388a431e52be194e2d10e952a25fa74e01203/687474703a2f2f3133302e3232332e32392e3138342f73637265656e73686f74732f726561645f70616c656f6772617068792e706e67)
(image by Andrea Schlosser) 

#### Linking multiple editions to a baseline:
![Multiple editions](https://github.com/readsoftware/dependencies/blob/master/wiki_images/LinkedEditions.png)

#### Linking multiple baselines to an edition:
![Linked baselines](https://github.com/readsoftware/dependencies/blob/master/wiki_images/LinkingBaselines.png)

# READ Team
READ is being developed by a core team consisting of Stefan Baums (Munich), Andrew Glass (Seattle), Ian McCrabb (Sydney) and Stephen White (Venice) with contribution from Andrea Schlosser (Munich). READ development has received generous funding from the [Bavarian Academy of Sciences and Humanities](https://www.en.gandhara.indologie.uni-muenchen.de/index.html), the [Prakaś Foundation](http://www.prakas.org), the [University of Lausanne](http://www.unil.ch/slas/home.html), the [University of Washington](http://ebmp.org) and the [University of Sydney](http://sydney.edu.au/arts/research/read). READ is open‐source software under the terms of the GNU General Public License version 3.

## Contact:
[Stefan Baums](mailto:baums@lmu.de),
[Andrew Glass](mailto:asg@uw.edu),
[Ian McCrabb](mailto:ian@prakas.org),
[Stephen White](mailto:stephenawhite57@gmail.com)
