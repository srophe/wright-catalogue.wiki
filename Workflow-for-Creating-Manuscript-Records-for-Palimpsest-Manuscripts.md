---
Title: Workflow for Creating Manuscript Records for Palimpsest Manuscripts
Author: William L. Potter
Date: 2022-01-06
---

# Creating Palimpsest Manuscript Records

In most cases in Wright has not catalogued the upper and lower text of palimpsest manuscripts under separate entries. However, Syriaca.org still requires a separate URI for each codicological unit, including the upper and lower texts of a palimpsest manuscript. The following workflow provides an efficient method of creating TEI XML records for palimpsest manuscripts. For full documentation, see the [Syriaca TEI for MSS Manual](https://docs.google.com/document/d/175Yx1uf_HaXRA6O36p83vf-ECFWLGFNbUXoDF7ffVDs), under [7. <msPart>: Manuscript Parts](https://docs.google.com/document/d/175Yx1uf_HaXRA6O36p83vf-ECFWLGFNbUXoDF7ffVDs/edit#heading=h.823ahw9m3p72).

## Palimpsest Manuscripts with No Other Parts

If a palimpsest record only needs manuscript parts for the upper and lower texts, i.e. it would otherwise be a single manuscript record, the following procedure should be employed. For an example of this type of manuscript, see BL Add MS 14,615, http://syriaca.org/manuscript/355 (Wright, _Catalogue_, 2:840-842)

1. Mint URIs for the upper and lower texts.
    - Copy the [Wright Decoder](https://docs.google.com/spreadsheets/d/183Sm8nyRtlE2Ucl5JyLg4_RvXSgTF-xB0ceacj2n3BY/edit#gid=0) row for the composite manuscript, e.g. manuscript 355.
    - Paste the row at the bottom of the Decoder.
    - Change the following columns: Shelfmark (Column A); Wright's dating (Column F); and **especially URI (Column G)**.
    - Take care when assigning the new URI that you use the next available URI number. This is currently listed in the column G header and should update automatically.
    - Leave a note in Editing questions and comments (Column N) giving the URI number for the composite manuscript
2. Create TEI XML records for the upper and lower texts
    - Create these records as you normally would
    - Name each file according to its associated URI
3. Include only catalogue information that pertains to the upper text in the upper text file; do the same for the lower text file.
4. To create the final composite manuscript record for the palimpsest, follow the [Instructions for Nesting Manuscript Part Records into a Composite File](https://github.com/srophe/wright-catalogue/wiki/Nesting-Manuscript-Part-Records-into-a-Composite-File), treating the upper and lower texts as the manuscript parts
    - Per the [Syriaca TEI for MSS Manual](https://docs.google.com/document/d/175Yx1uf_HaXRA6O36p83vf-ECFWLGFNbUXoDF7ffVDs), order the files so that the upper text is the first `<msPart>` element and the lower text is the last. If there are multiple layers of re-writing, they should be ordered from most recent to most ancient, numbering the upper text sequentially and leaving the lower text unnumbered. E.g., three layers of re-writing should be labelled and ordered as follows: upper text 1, upper text 2, lower text.

## Palimpsest Manuscripts that are Parts of a Composite Manuscript

One or more parts of a composite manuscript may themselves be palimpsests. For example, BL MS Add. 14,631, foll. 45-53 (http://syriaca.org/manuscript/381, Wright, _Catalogue_, 2:815) is palimpsest **and** is a manuscript part of the composite BL MS Add. 14,631 (http://syriaca.org/manuscript/381). In such cases, the following procedure should be employed.

1. Treat the URI of the manuscript part as the URI for the upper text (or most recent upper text if there are multiple layers of rewriting)
    - Rename the Decoder row to reflect the fact that this URI refers to the upper text, e.g. for ms-381: BL MS Add. 14,631, foll. 45-53, upper text
    - Since there is already a URI for the composite manuscript (in this case 378), no separate composite URI is required.
2. Mint a new URI for the lower text, following the procedure outlined above in step 1
3. Create TEI XML records for the upper and lower texts (same as step 2 above)
4. Include only catalogue information that pertains to the upper text in the upper text file; do the same for the lower text file. (same as step 3 above)
5. Create the final, composite manuscript record following the [Instructions for Nesting Manuscript Part Records into a Composite File](https://github.com/srophe/wright-catalogue/wiki/Nesting-Manuscript-Part-Records-into-a-Composite-File) (same as step 4 above)
    - Be sure to specify the proper order of the manuscript parts. The manuscript parts should follow folio order, and when the parts that are palimpsest occur, the upper text should precede the lower text.
