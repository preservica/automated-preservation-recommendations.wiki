## Introducing SIARD

The [Software-Independent Archiving of Relational Databases (SIARD)](https://siard.dilcis.eu/) file format was originally developed by the Swiss Federal Archives, with version 1.0 launching in 2007, and version 2.0 following in 2015.

As its name suggests, it is a format designed for the archiving of relational databases and can handle such databases from a range of vendors. It effectively flattens the original database structure into a package containing predominantly XML data.

## SIARD in PRONOM

SIARD was introduced into PRONOM in the [v21 update back on 8 September 2009](https://cdn.nationalarchives.gov.uk/documents/DROID_SignatureFile_V21.xml). It was given the [PUID fmt/161](https://www.nationalarchives.gov.uk/PRONOM/fmt/161) and had the following information:

```
<FileFormat ID="876" Name="Software-Independent Archiving of Relational Databases" Version="2.0" PUID="fmt/161">
<Extension>siard</Extension>
</FileFormat>
```

Oddly it was given the version number 2.0, despite at the time version 2.0 being approximately six years away from release.

The name was slightly adjusted in the [v38, 3 August 2010 PRONOM release](https://cdn.nationalarchives.gov.uk/documents/DROID_SignatureFile_V38.xml), to 'SIARD (Software-Independent Archiving of Relational Databases) 2.0', but it wasn't until the [v73 release on 27 February 2014](https://cdn.nationalarchives.gov.uk/documents/DROID_SignatureFile_V73.xml) that a correction to the version number was applied. fmt/161 was renamed to 'SIARD (Software-Independent Archiving of Relational Databases) 1.0.'

A file format identification signature was associated with fmt/161 from v38 onwards. Although this signature has evolved a little bit, it has always been seeking a string with the value `xmlns="http://www.bar.admin.ch/xmlns/siard/1.0/metadata.xsd"` - clearly version 1.0.

The SIARD 2.0 file format launched the following year, and it was later added to PRONOM in the [v89 update, on 8 March 2017](https://cdn.nationalarchives.gov.uk/documents/DROID_SignatureFile_V89.xml), as [fmt/995 'SIARD (Software-Independent Archiving of Relational Databases) 2.0.'](https://www.nationalarchives.gov.uk/PRONOM/fmt/995)

SIARD 2.1 was added in the [v94 update on 17 September 2018](https://cdn.nationalarchives.gov.uk/documents/DROID_SignatureFile_V94.xml), and at the time of writing, [SIARD 2.2, for which the specification was formally approved in August 2021](https://siard.dilcis.eu/specification/SIARD_2_2.pdf) has yet to be added to PRONOM.

## Implications for file format identification

Any fmt/161 identified with a PRONOM update older than v73 - 27 February 2014 should certainly be recharacterized to ensure naming consistency and to avoid the confusion of having an incorrect version number.

Any fmt/161 identified with a PRONOM update older than v89 - 8 March 2017 that identified by extension only would benefit from re-identification, as these may have been early instances of SIARD 2.0.

## Conclusions

Version numbers are occasionally updated within PRONOM. Commonly this is done to make a very precise version number a little more general, so e.g. version 2.0 might instead become version 2.x, or version 1 might become version 1-3, to reflect that the underlying file format didn't change across multiple software versions.

In this case the denotation of version 2.0 at a time long before the file format had a version 2.0 specification may have been a mistake or a misinterpretation of the initial specification, so the adjustment in v73 was probably the correct decision at the time. 

It's simply unfortunate that the later introduction of the file format SIARD 2.0 means that there have been two separate PRONOM PUIDs associated with 'SIARD 2.0' at different times. This is thankfully an extremely rare and unusual occurrence!


