## PUIDs

PRONOM Unique Identifiers (PUIDs) were designed to be persistent, and are allocated in a sequential order. An historic quirk means that file format PUIDs either follow an 'fmt/xxx' or an 'x-fmt/xxx' form, where xxx represents a numeric value.

Creating an ordered list of PRONOM PUIDs reveals a discrepancy however:

|PUID|Format Name|Version|
|---|---|---|
|x-fmt/364|SuperCalc Spreadsheet|5|
|x-fmt/365|TeX Binary File||
|x-fmt/367|Truevision TGA Bitmap|1.0|
|x-fmt/368|VisiCalc Database||
|x-fmt/369|Vista Pro Graphics||

**So what happened to x-fmt/366?**

## The origin of x-fmt PUIDs

The [PRONOM Unique Identifier Scheme](https://www.nationalarchives.gov.uk/aboutapps/pronom/pdf/pronom_unique_identifier_scheme.pdf) explains that the 'x-' token is used to "provide temporary, private or experimental namespaces." In essence this means that they were designed as temporary identifiers and arguably should never have been made available on the public version of PRONOM. 

In practice x-fmt PUIDs kept being made public up until the v17 PRONOM update on 5 June 2009. Deeper analysis has revealed that in almost all cases, x-fmt PUIDs at the time of addition to PRONOM did not have associated file format identification signatures, whereas until that time almost all standard fmt PUIDs did. The PRONOM community of researchers has since bridged that gap so today a significant proportion of x-fmt PUIDs do now have identification signatures.

Since x-fmt PUIDs were intended to be temporary, there was a proposal to turn all x-fmt PUIDs to fmt PUIDs, however as soon as PRONOM data is made public, people start using it, so any removal of published PUIDs may have had an adverse effect for people who had started to use such PUIDs as part of their digital archiving and preservation planning activities. Plans to make that transition were therefore shelved by The National Archives, having consulted with the wider PRONOM user community.

## PRONOM behind the scenes

The editorial interface for PRONOM has long been a Microsoft Access front-end, backed by a Microsoft SQL back-end database, although work is underway to modernise the platform. 

When a new format is added to PRONOM it is automatically given an x-fmt PUID, and the data entrant needs to press a button to allocate a final fmt PUID. Once the button has been pressed, it can't be reversed without directly editing the underlying data in the database at the back-end, as opposed to the front-end editorial interface.

## Tracing the history

A secondary identifier exists for every format in addition to the PUID - a simple, sequential primary key, common to any relational database technology, in this case called the FileFormat ID. Looking back at the data, for example from the [v10 PRONOM update](https://cdn.nationalarchives.gov.uk/documents/DROID_SignatureFile_V10.xml) we see:

```
<FileFormat ID="532" Name="TeX/LaTeX Device-Independent Document" PUID="x-fmt/366">
<Extension>dv1</Extension>
</FileFormat>
```

So the PUID x-fmt/366 has a FileFormat ID of 532.

[In the v17 update of PRONOM](https://cdn.nationalarchives.gov.uk/documents/DROID_SignatureFile_V17.xml) on 5 June 2009, x-fmt/366 disappeared, but looking again at the underlying data we see:

```
<FileFormat ID="532" Name="Device Independent File Format" PUID="fmt/160" MIMEType="application/x-dvi">
<Extension>dvi</Extension>
</FileFormat>
```

So the primary key for FileFormat ID 532 is now associated with the PUID fmt/160. Not only that, but the format name has changed from 'TeX/LaTeX Device-Independent Document' to 'Device Independent File Format', and the format now has a MIME/Media type associated with it. We also have a very subtle change to the extension, from 'dv1' to 'dvi'.

So what has likely happened is that the researcher working on PRONOM has updated some information in the database, and while doing so clicked the button to create a new fmt PUID that has replaced the existing PUID of x-fmt/366.

This isn't the end of the story for fmt/160 however. [At a later update of PRONOM, v58](https://cdn.nationalarchives.gov.uk/documents/DROID_SignatureFile_V58.xml) on 21 March 2012 the name changes again:

```
<FileFormat ID="532" MIMEType="application/x-dvi" Name="TeX/LaTeX Device Independent Document" PUID="fmt/160">
<InternalSignatureID>605</InternalSignatureID>
<Extension>dvi</Extension>
</FileFormat>
```

Not only has the name changed back to something very close to the original (minus a dash character) 'TeX/LaTeX Device Independent Document' but we now also have a file format identification signature associated with it for the first time.

## Implications for file format identification

Certainly if there are any files that have ever been identified as x-fmt/366 then these must be re-identified as that PUID no longer exists, but this is likely to be vanishingly rare due to the time period in which that change took place.

Any fmt/160 identified with a PRONOM update older than v58 should also be re-identified, since before that point identification would have been based on extension alone, which may not be as accurate as identification based on file format signature.

## Conclusions

It is good that the PRONOM entry to represent this version of the TeX/LateX Device Independent Document wasn't actually deleted, and that we can trace this history!

File format entries otherwise do not get deleted as a matter of course and instead if something is no longer relevant then a file format entry may be marked as '_deprecated_,' but should never be outright deleted.

In some ways it is surprising that x-fmt/366 is the only PUID so far to have been lost in this way, but I certainly hope this is the last!


