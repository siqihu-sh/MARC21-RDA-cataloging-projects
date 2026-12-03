# Bibliographic Metadata and Resource Description Portfolio (IS 585)

This repository contains bibliographic records and cataloging reflections completed for IS 585 (Bibliographic Metadata) at the School of Information Sciences, University of Illinois Urbana-Champaign (Fall 2025). 

The portfolio demonstrates the application of cataloging standards, specifically RDA (Resource Description and Access) and MARC21, to describe and provide access to resources in a variety of formats including motion pictures, audiobooks, serialized fiction, multi-contributor adaptations, and self-published works.

## Standards and Frameworks Applied
- **Metadata Format:** MARC21 (Bibliographic)
- **Descriptive Standards:** RDA (Resource Description and Access), LC RI (Library of Congress Romanization/Resource Description)
- **Classification Systems:** Library of Congress Classification (LCC), Dewey Decimal Classification (DDC)
- **Subject Access & Authority Control:** Library of Congress Subject Headings (LCSH), LC Name Authority File (NAF)

## Index of Bibliographic Records

Full MARC21 formats for these records are stored as text files in the `marc21-records/` directory.

| Record | Title | Format | Key Cataloging Features & Challenges |
| :--- | :--- | :--- | :--- |
| **01** | *The Great Gatsby* (1974) | Motion Picture (DVD) | Distinguishing production roles (508) from cast members (511) and mapping creators via 245 and 700 added entries. |
| **02** | *The Making of Another Major Motion Picture Masterpiece* (2023) | Audiobook (CD) | Mapping "full cast" narrators and processing complex multi-performer 511 and 700 relationship fields. |
| **03** | *Fourth Wing* (2023) | Serialized Fiction | Recording series treatment (490/800) and using external authoritative sources for series validation. |
| **04** | *The Almost Nearly Perfect People* (2016) | Nonfiction | Analyzing geographic boundaries (Scandinavia vs. Nordic countries) in LCSH to ensure comprehensive subject access. |
| **05** | *Brain on Fire* (2022) | Nonfiction (Biography) | Handing multi-ISBN metadata, connecting autobiography with biography subjects, and applying standard LCC class RC600. |
| **06** | *The Secret Life of Sunflowers* (2022) | Self-Published Fiction | Calculating the LCC Cutter expansion (PS3613.O56) for a self-published author lacking a pre-existing LC authority record. |
| **07** | *Braiding Sweetgrass for Young Adults* (2022) | Adaptation | Describing collaborative and adaptational linkages (700 $i relationship) for a young-adult adapted text. |
| **08** | *The Only Woman in the Room* (2019) | Historical Fiction | Addressing historical subdivision limitations in LCSH for biographical narrative fiction. |

## Analysis of Key Cataloging Decisions

### 1. Handling Subject and Regional Boundaries (Record #4)
When cataloging Michael Booth’s *The Almost Nearly Perfect People*, the geographic region covered (Nordic countries, including Finland and Iceland) conflicted with the narrow definition of the Library of Congress Subject Heading (LCSH) for `Scandinavia`, which strictly refers to Denmark, Norway, and Sweden. Upon reviewing LCSH scope notes—which permit `Scandinavia` to expand to other Nordic nations depending on context—the decision was made to use `Scandinavia` alongside individual national headings to avoid excluding Finland and Iceland from search results.

### 2. Formulating Classification and Cutter Numbers for Self-Published Works (Record #6)
For Marta Molnar's *The Secret Life of Sunflowers*, no Name Authority Record or Library of Congress classification existed. Research was conducted to verify her work falls within LCC range PS3600–3626 for contemporary American authors. By utilizing the LCC Cutter Table, the surname Molnar was calculated to Cutter `.O56` under class PS3613. Shelflist checks were performed to ensure this Cutter did not conflict with any existing authors.

### 3. Managing Relationship Linkages and Collaborative Adaptations (Record #7)
Cataloging Robin Wall Kimmerer’s *Braiding Sweetgrass for Young Adults* required managing relationship linking for an adaptation. The illustrator (Nicole Neidhardt) was treated as a creator-level contributor due to the extensive visual narrative, and was accounted for in the 245 and 700 fields. A 700 relationship field with subfield `$i` (adaptation of) was implemented to accurately link the young adult edition to the original publication.

## Records Directory
The full record transcriptions and their respective cataloging reflections can be found in the following files:
* [record1_motion_picture.txt](./marc21-records/record1_motion_picture.txt)
* [record2_audiobook.txt](./marc21-records/record2_audiobook.txt)
* [All Record Files](./marc21-records/)
