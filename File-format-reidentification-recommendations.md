The list below represents a set of recommendations for the re-identification of file formats, based on changes over time to the PRONOM file format registry.

Some notes about the data:
* Many recommendations reflect historic or current identification uncertainty.
* Where a date is used, e.g. <01/05/2013, dates are currently given in DD/MM/YYYY format. This will be adjusted soon to resolve any confusion or ambiguity
* Dates given represent the release date of the PRONOM update in which the significant change has occurred, not the date in which that PRONOM update has been implemented in any particular system. A fuller way to express the purpose of a date given is: "files that were last identified with a PRONOM data version older than this date."
* Deprecated formats should usually be re-identified at the earliest opportunity.
* File formats that have never had a 'signature-based' identification mechanism (i.e. those that were identified by extension alone) may benefit from periodic re-identification, in case PRONOM has been updated with a matching signature pattern that will result in a more certain identification outcome. Note that some formats, such as CSV or plain text files may never be able to be given a file format identification signature, so these may be poor candidates for re-identification as are unlikely to gain a new positive identification outcome.
* Files that previously lacked a positive 'signature-based' identification outcome in cases where the reported file format now has one, are likely to benefit from one-off re-identification, as they should either gain a positive identification outcome, or may no longer be presumed to be of a given format type, which can be a useful prompt for further investigation to uncover the specific format.
* Entries marked 'name update' alone are generally considered low priority. Re-identification in this case is likely beneficial for consistency, particularly with regard to file format reports.
* The term 'recharacterize' is used throughout the data as it is usually the recharacterization workflow in Preservica that will trigger a re-identification process, from which further recharacterization (and migration) processes may follow, depending on your format policies.
* This data is not yet a full assessment of every format in PRONOM. The initial update is based on assessment of approximately 1,100 PRONOM entries.
* This data will continue to be updated, particularly following PRONOM updates. Visit often!

Recommendations from V112
|PUID |Format Name |Format Version |Recommended Action |
|-----|-----|-----|-----|
|x-fmt/13|Tab-separated Values||Name update|
|x-fmt/128|Microsoft Excel Workspace File||Name update and lower than fmt/1858|
|x-fmt/415|Java Class File||Name update|
|fmt/275|Microsoft Access Database File|2007|Name update|
|fmt/803|Encase Image File/Expert Witness Compression File||Name update|
|fmt/938|Python Source Code File||Name update|
|fmt/175|Microsoft Excel for Macintosh|2001|Deprecated|
|fmt/176|Microsoft Excel for Macintosh|2002|Deprecated|
|fmt/177|Microsoft Excel for Macintosh|2004|Deprecated|
|fmt/101|Extensible Markup Language|1.0|new lower priorities|
|fmt/438|Digital Negative Format (DNG)|1.3|lower priority than fmt/1849|
|x-fmt/394|WordPerfect for MS-DOS/Windows Document|5.1|lower priority than fmt/1850|
|fmt/1725|Capture One Settings File ||lower priority than fmt/1857|

Recommendations from V110-111
|PUID |Format Name |Format Version |Recommended Action |
|-----|-----|-----|-----|
|x-fmt/44|WordPerfect for MS-DOS/Windows Document|6.x|Name update|
|x-fmt/66|Microsoft Access Database File|2.0|Name update|
|x-fmt/102|3D Studio (DOS) 2D Shape File||Name update; Previously extension only|
|x-fmt/238|Microsoft Access Database File|95|Name update|
|x-fmt/239|Microsoft Access Database File|97|Name update|
|x-fmt/240|Microsoft Access Database File|2000|Name update|
|x-fmt/241|Microsoft Access Database File|2002|Name update|
|fmt/470|Asymetrix Toolbook File|1-5|Name update; Previous signature was very general and new format versions now introduced|
|fmt/645|Exchangeable Image File Format (Compressed)|2.21|Name update|
|fmt/1215|Reduced Resolution Dataset||Name update|
|fmt/1315|GL Transmission Format (Text)|2.x|Name update|
|x-fmt/120|Microsoft Works for Windows|4.0|Deprecated|
|x-fmt/414|Windows Cabinet File||Multiple new lower priorities|
|fmt/1280|NCH Dictation Audio File||New lower priority than x-fmt/394 WordPerfect for MS-DOS/Windows Document 5.1|
|fmt/899|Windows Portable Executable 32 bit||New lower priority than fmt/1795 Asymetrix Toolbook File 6-11.5|
|fmt/101|Extensible Markup Language 1.0||Multiple new lower priorities|
|fmt/134|MPEG 1/2 Audio Layer 3||Multiple new lower priorities|
|fmt/102|Extensible Hypertext Markup Language 1.0||Has been (incorrectly) given lower priority to two formats in v110. One is corrected in v111, one remains.|
|fmt/729|SQLite Database File Format 3||New lower priority than fmt/1826 Audacity Project File 3.x|
|fmt/412|Microsoft Word for Windows 2007 onwards||New lower priority than fmt/1827 DOCX Strict OOXML Document 2007 onwards|
|fmt/214|Microsoft Excel for Windows 2007 onwards||New lower priority than fmt/1828 XLSX Strict OOXML Spreadsheet 2007 onwards|
|fmt/215|Microsoft Powerpoint for Windows 2007 onwards||New lower priority than fmt/1829 PPTX Strict OOXML Presentation 2007 onwards|
|x-fmt/387|Exchangeable Image File Format (Uncompressed) 2.2||Multiple new lower priorities (DNG versions)|
|x-fmt/388|Exchangeable Image File Format (Uncompressed) 2.1||Multiple new lower priorities (DNG versions)|
|x-fmt/399|Exchangeable Image File Format (Uncompressed) 2.0||Multiple new lower priorities (DNG versions)|
|fmt/154|Tagged Image File Format for Electronic Photography (TIFF/EP) ||Multiple new lower priorities (DNG versions)|
|fmt/202|Nikon Digital SLR Camera Raw Image File ||Multiple new lower priorities (DNG versions)|
|fmt/353|Tagged Image File Format ||Multiple new lower priorities (DNG versions)|
|fmt/1218|SubRip Subtitle File||Previously extension only|

Recommendations from V109
|PUID |Format Name |Format Version |Recommended Action |
|-----|-----|-----|-----|
|x-fmt/422|Java Language Source Code File||Name update|
|fmt/198|MPEG Audio Stream Layer II||Name update|
|fmt/1062|Hasselblad 3FR Raw Image||New signature implemented|
|fmt/353|TIFF||New signature for fmt/1062 that has higher priority|
|x-fmt/387|Exchangeable Image File Format (Uncompressed)|2.2|New signature for fmt/1062 that has higher priority|
|x-fmt/388|Exchangeable Image File Format (Uncompressed)|2.1|New signature for fmt/1062 that has higher priority|
|x-fmt/399|Exchangeable Image File Format (Uncompressed)|2|New signature for fmt/1062 that has higher priority|
|x-fmt/406|Postscript|2|Problem with fmt/123 between 10/03/2022 and 01/11/2022|
|fmt/142|Waveform Audio (WAVEFORMATEX)||<01/11/2022 very small chance of false positive that should be fmt/143|

Recommendations up to V108

|PUID |Format Name |Format Version |Recommended Action |
|-----|-----|-----|-----|
|fmt/1|Broadcast WAVE|0 Generic|<18/02/2015 must be recharacterized as these will now have a non-generic identification|
|fmt/2|Broadcast WAVE|1 Generic|<18/02/2015 must be recharacterized as these will now have a non-generic identification|
|fmt/3|Graphics Interchange Format|87a|LOW: <01/05/2013 - name update|
|fmt/4|Graphics Interchange Format|89a|LOW: <01/05/2013 - name update|
|fmt/6|Waveform Audio| |<27/09/2016 should be recharacterized as may now have a more specific identification outcome|
|fmt/7|Tagged Image File Format|3|Deprecated as of update v51 - 15/07/2011|
|fmt/8|Tagged Image File Format|4|Deprecated as of update v51 - 15/07/2011|
|fmt/9|Tagged Image File Format|5|Deprecated as of update v51 - 15/07/2011|
|fmt/10|Tagged Image File Format|6|Deprecated as of update v51 - 15/07/2011|
|fmt/11|Portable Network Graphics|1|<27/07/2016 - could be Animated PNG|
|fmt/13|Portable Network Graphics|1.2|<25/10/2012 are likely to have dual identification with fmt/11 and should be recharacterized|
|fmt/14|Acrobat PDF 1.0 - Portable Document Format|1|<14/02/2022 Possibly a pdf subset such as PDF/A or PDF/X - new PDF/A ID variants were introduced v101|
|fmt/15|Acrobat PDF 1.1 - Portable Document Format|1.1|<14/02/2022 Possibly a pdf subset such as PDF/A or PDF/X - new PDF/A ID variants were introduced v101|
|fmt/16|Acrobat PDF 1.2 - Portable Document Format|1.2|<14/02/2022 Possibly a pdf subset such as PDF/A or PDF/X - new PDF/A ID variants were introduced v101|
|fmt/17|Acrobat PDF 1.3 - Portable Document Format|1.3|<14/02/2022 Possibly a pdf subset such as PDF/A or PDF/X - new PDF/A ID variants were introduced v101|
|fmt/18|Acrobat PDF 1.4 - Portable Document Format|1.4|<14/02/2022 Possibly a pdf subset such as PDF/A or PDF/X - new PDF/A ID variants were introduced v101|
|fmt/19|Acrobat PDF 1.5 - Portable Document Format|1.5|<14/02/2022 Possibly a pdf subset such as PDF/A or PDF/X - new PDF/A ID variants were introduced v101|
|fmt/20|Acrobat PDF 1.6 - Portable Document Format|1.6|<14/02/2022 Possibly a pdf subset such as PDF/A or PDF/X - new PDF/A ID variants were introduced v101|
|fmt/37|Microsoft Word for Windows Document|1|fmt/37 should be periodically recharacterized as extension only|
|fmt/38|Microsoft Word for Windows Document|2|fmt/38 should be periodically recharacterized as extension only|
|fmt/40|Microsoft Word Document|97-2003|<17/12/2015 may benefit from recharacterisation due to the more specific format subsets (template, password protected) introduced in signature update 83|
|fmt/41|Raw JPEG Stream| |<27/10/2021 - could be JPEG subset|
|fmt/45|Rich Text Format|1.0-1.4|<15/07/2011 should be recharacterized as these may now identify as fmt/355|
|fmt/46|Rich Text Format|1.1|Deprecated as of update v65 - 25/10/2012|
|fmt/47|Rich Text Format|1.2|Deprecated as of update v65 - 25/10/2012|
|fmt/48|Rich Text Format|1.3|Deprecated as of update v65 - 25/10/2012|
|fmt/49|Rich Text Format|1.4|Deprecated as of update v65 - 25/10/2012|
|fmt/50|Rich Text Format|1.5-1.6|<15/07/2011 - could be RTF 1.9|
|fmt/51|Rich Text Format|1.6|Deprecated as of update v65 - 25/10/2012|
|fmt/52|Rich Text Format|1.7|<15/07/2011 will now get a specific identification outcome|
|fmt/53|Rich Text Format|1.8|<15/07/2011 will now get a specific identification outcome|
|fmt/55|Microsoft Excel 2.x Worksheet (xls)|2|LOW: <19/07/2013 - name update|
|fmt/56|Microsoft Excel 3.0 Worksheet (xls)|3|LOW: <28/08/2012 - name update|
|fmt/57|Microsoft Excel 4.0 Worksheet (xls)|4S|LOW: <22/10/2009 - name update|
|fmt/58|Microsoft Excel 4.0 Workbook (xls)|4W|LOW: <22/10/2009 - name update|
|fmt/59|Microsoft Excel 5.0/95 Workbook (xls)|5/95|<18/12/2012 could potentially be a different Excel format|
|fmt/60|Excel 95 Workbook (xls)|7|fmt/60 must be recharacterized as this was deprecated in Signature update 84 - 21/01/2016|
|fmt/61|Microsoft Excel 97 Workbook (xls)|8|<17/09/2018 may get a more specific outcome|
|fmt/62|Microsoft Excel 2000-2003 Workbook (xls)|8X|fmt/62 should be recharacterized as they should identify as something else - likely fmt/61 due to the container signature - however fmt/62 should also likely be deprecated unless a more accurate distinct signature can be found|
|fmt/63|Drawing Interchange File Format (ASCII)|Generic|<01/10/2020 may get a more specific identification outcome|
|fmt/91|Scalable Vector Graphics|1|<25/10/2012 may be alternative SVG version|
|fmt/94|Virtual Reality Modeling Language|2|LOW: <11/06/2012 - name update|
|fmt/95|Acrobat PDF/A - Portable Document Format|1a|LOW:  <15/07/2011 - name update|
|fmt/96|Hypertext Markup Language| |<01/10/2020 should be recharacterized as these may get a more specific identification outcome|
|fmt/97|Hypertext Markup Language|2|<01/10/2020 should be recharacterized as these may get a more specific identification outcome|
|fmt/98|Hypertext Markup Language|3.2|<01/10/2020 may get a more specific identification outcome|
|fmt/99|Hypertext Markup Language|4|<01/10/2020 should be recharacterized as these may get a more specific identification outcome|
|fmt/100|Hypertext Markup Language|4.01|<01/10/2020 may get a more specific identification outcome|
|fmt/101|Extensible Markup Language|1|<29/06/2022 - could be XML subset|
|fmt/102|Extensible Hypertext Markup Language|1|<01/10/2020 should be recharacterized as these may get a more specific identification outcome|
|fmt/103|Extensible Hypertext Markup Language|1.1|<01/10/2020 should be recharacterized as these may get a more specific identification outcome|
|fmt/111|OLE2 Compound Document Format| |<29/06/2022, however fmt/111 is a special case as it is one of the triggers for container ID. Theoretically it should be recharacterized with each container update that includes an OLE2 trigger, however scanning ole2 can potentially be very intensive from a processing perspective so it may be beneficial to target recharacterisation here very carefully|
|fmt/122|Encapsulated PostScript File Format|1.2|<19/07/2013 may have a more specific outcome|
|fmt/123|Encapsulated PostScript File Format|2|<19/07/2013 may have a more specific outcome|
|fmt/124|Encapsulated PostScript File Format|3|<19/07/2013 may have a more specific outcome|
|fmt/131|Advanced Systems Format| |<25/10/2012 could be alternative subset|
|fmt/134|MPEG 1/2 Audio Layer 3| |<29/06/2022 should be recharacterized due to potential for unexpected ID clashes. It would be ideal if this could be limited to files that previously had multiple identification|
|fmt/137|OpenDocument Spreadsheet|1|LOW: <01/12/2010 - name update|
|fmt/141|Waveform Audio (PCMWAVEFORMAT)| |<18/02/2015 may be more specific WAV type. <21/03/2012 would have been extension only|
|fmt/142|Waveform Audio (WAVEFORMATEX)| |<01/10/2020 should be recharacterized as may now have a more specific identification outcome. <28/08/2012 there is a chance that this will instead be fmt/143|
|fmt/143|Waveform Audio (WAVEFORMATEXTENSIBLE)| |<18/02/2015 should be recharacterized as may now have a more specific identification outcome|
|fmt/144|Acrobat PDF/X - Portable Document Format - Exchange 1:1999| |<28/08/2012 would have been extension only. <22/10/2009 - name update|
|fmt/145|Acrobat PDF/X - Portable Document Format - Exchange 1:2001| |<28/08/2012 would have been extension only. <22/10/2009 - name update|
|fmt/146|Acrobat PDF/X - Portable Document Format - Exchange 1a:2003| |LOW: <22/10/2009 - name update|
|fmt/147|Acrobat PDF/X - Portable Document Format - Exchange 2:2003| |<28/08/2012 would have been extension only. <22/10/2009 - name update|
|fmt/148|Acrobat PDF/X - Portable Document Format - Exchange 3:2003| |<28/08/2012 would have been extension only. <22/10/2009 - name update|
|fmt/151|JPX (JPEG 2000 part 2)| |<28/08/2012 would have been extension only|
|fmt/153|Tagged Image File Format for Image Technology (TIFF/IT)| |fmt/153 should be periodically recharacterized as extension only|
|fmt/154|Tagged Image File Format for Electronic Photography (TIFF/EP)| |<27/03/2015 could get alternative identification outcome|
|fmt/155|Geographic Tagged Image File Format (GeoTIFF)| |<11/06/2012 would have been extension only|
|fmt/156|Tagged Image File Format for Internet Fax (TIFF-FX)| |Any signature-based identification of fmt/156 should now identify as fmt/353. Any extension-based identification of fmt/156 should be periodically recharacterized as extension only|
|fmt/157|Acrobat PDF/X - Portable Document Format - Exchange 1a:2001| |LOW: <22/10/2009 - name update|
|fmt/158|Acrobat PDF/X - Portable Document Format - Exchange 3:2002| |LOW: <22/10/2009 - name update|
|fmt/160|TeX/LaTeX Device Independent Document| |<21/03/2012 would have been extension only. name update|
|fmt/161|SIARD (Software-Independent Archiving of Relational Databases)|1.0|Any fmt/161 identified with a PRONOM update older than v73 - 27 February 2014 should certainly be recharacterized to ensure naming consistency and to avoid the confusion of having an incorrect version number. Any fmt/161 identified with a PRONOM update older than v89 - 8 March 2017 that identified by extension only would benefit from re-identification, as these may have been early instances of SIARD 2.0|
|fmt/162|Microsoft Multiplan|4|fmt/162 should be periodically recharacterized as extension only. May benefit from file format research|
|fmt/163|Microsoft Works Word Processor 1-3 for DOS and 2 for Windows| |<18/12/2012 would have been extension only. name update|
|fmt/164|Microsoft Works Word Processor for DOS|1.12|Deprecated as of update v66 - 18/12/2012|
|fmt/165|Microsoft Works Word Processor for DOS|2|Deprecated as of update v66 - 18/12/2012|
|fmt/166|Microsoft Works Spreadsheet|1-5|<28/08/2012 would have been extension only. Name update|
|fmt/167|Microsoft Works Spreadsheet for DOS|1.12|Deprecated as of update v84 - 21/01/2016|
|fmt/168|Microsoft Works Spreadsheet for DOS|2|Deprecated as of update v84 - 21/01/2016|
|fmt/172|Microsoft Excel for Macintosh|3|Deprecated as of update v84 - 21/01/2016|
|fmt/173|Microsoft Excel for Macintosh|4|Deprecated as of update v84 - 21/01/2016|
|fmt/174|Microsoft Excel for Macintosh|98|Deprecated as of update v84 - 21/01/2016|
|fmt/175|Microsoft Excel for Macintosh|2001|fmt/175 should be periodically recharacterized as extension only|
|fmt/176|Microsoft Excel for Macintosh|2002|fmt/176 should be periodically recharacterized as extension only|
|fmt/177|Microsoft Excel for Macintosh|2004|fmt/177 should be periodically recharacterized as extension only|
|fmt/178|Microsoft Excel for Macintosh|X|Deprecated as of update v84 - 21/01/2016|
|fmt/179|Microsoft PowerPoint for Macintosh|4|fmt/179 should be periodically recharacterized as extension only|
|fmt/180|Microsoft PowerPoint for Macintosh|98|Deprecated as of update v84 - 21/01/2016|
|fmt/181|Microsoft PowerPoint for Macintosh|2001|fmt/181 should be periodically recharacterized as extension only|
|fmt/182|Microsoft PowerPoint for Macintosh|X|Deprecated as of update v84 - 21/01/2016|
|fmt/189|Microsoft Office Open XML|2007 onwards|fmt/189 is a special case as it is one of the triggers for container ID. Theoretically it should be recharacterized with each container update that includes a OOXML trigger.|
|fmt/190|Adobe FrameMaker Document|5|<19/07/2013 would have been extension only. <11/06/2012 - name update|
|fmt/192|Kodak Digital Camera Raw Image File| |<25/07/2017 would have been extension only|
|fmt/193|Digital Moving Picture Exchange Bitmap|1|There are now 11 formats that have a dpx extension but fmt/193 was the first. Any fmt/193 last identified <19/07/2013 should be recharacterized as these would previously have been extension-only and may now get a signature-based identification|
|fmt/194|FileMaker Pro Database|7+|<11/06/2012 would have been extension only. <25/07/2017 name update|
|fmt/196|Adobe InDesign Document|CS|<28/08/2013 would have been extension only. <19/07/2013 - name update|
|fmt/197|InstallShield Compiled Rules File| |<27/10/2021 would have been extension only|
|fmt/198|MPEG Audio Stream Layer II|Layer II|<15/07/2011 would have been extension only|
|fmt/199|MPEG-4 Media File| |<14/02/2022 v101 could be a more specific identification outcome, e.g. Canon Raw 3|
|fmt/200|Material Exchange Format|Operational Pattern 1a|<17/12/2015 may get a more specific outcome|
|fmt/201|Mathematica Notebook| |fmt/201 should be periodically recharacterized as extension only. May benefit from file format research|
|fmt/202|Nikon Digital SLR Camera Raw Image File| |<27/03/2015 could be an alternative outcome of DNG, and <18/02/2015 would have been extension only|
|fmt/203|Ogg Vorbis Codec Compressed Multimedia File| |<15/07/2011 would have been extension only|
|fmt/205|Synchronized Multimedia Integration Language| |<29/06/2022 would have been extension only|
|fmt/206|Structured Query Language Data| |fmt/206 should be periodically recharacterized as extension only, although unlikely to ID as anything else|
|fmt/208|Binary File| |fmt/208 should be periodically recharacterized as extension only, however these are unlikely to result in anything better if they are just binary files|
|fmt/209|Sound Designer II Audio File| |fmt/209 should be periodically recharacterized as extension only|
|fmt/210|Statistica Report File| | fmt/210 should be periodically recharacterized as extension only. both .str and Statistica may benefit from file format research|
|fmt/212|Information or Setup File| |fmt/212 should be periodically recharacterized as extension only,  although unlikely to result in alternative outcome|
|fmt/214|Microsoft Excel for Windows|2007 onwards|LOW: <28/08/2012 - name update|
|fmt/215|Microsoft Powerpoint for Windows|2007 onwards|<01/05/2013 - could be Office Theme instead|
|fmt/217|PaintShop Pro Browser Cache File| |<20/05/2011 would have been extension only|
|fmt/218|Microsoft FrontPage| |fmt/218 should be periodically recharacterized as extension only. There's a strong chance that these files have nothing to do with MS FrontPage|
|fmt/220|Microsoft Works Spreadsheet for Windows|2|Deprecated as of update v84 - 21/01/2016|
|fmt/221|Microsoft Works Word Processor for Windows|2|Deprecated as of update v66 - 18/12/2012|
|fmt/227|Microsoft Works Spreadsheet for Windows|2.0a|Deprecated as of update v84 - 21/01/2016|
|fmt/228|Microsoft Works Spreadsheet for Windows|3|Deprecated as of update v84 - 21/01/2016|
|fmt/229|Microsoft Works Spreadsheet for Windows|3.0a|Deprecated as of update v84 - 21/01/2016|
|fmt/230|Microsoft Works Spreadsheet for Windows|3.0b|Deprecated as of update v84 - 21/01/2016|
|fmt/231|Microsoft Works Spreadsheet for Windows|4|Deprecated as of update v84 - 21/01/2016|
|fmt/232|Microsoft Works Word Processor for Windows|2.0a|Deprecated as of update v66 - 18/12/2012|
|fmt/233|Microsoft Works Word Processor 3-4 for Windows| |<18/12/2012 would have been extension only. <11/06/2012 - name update|
|fmt/234|Microsoft Works Word Processor for Windows|3.0a|Deprecated as of update v66 - 18/12/2012|
|fmt/235|Microsoft Works Word Processor for Windows|3.0b|Deprecated as of update v66 - 18/12/2012|
|fmt/236|Microsoft Works Word Processor for Windows|4|Deprecated as of update v66 - 18/12/2012|
|fmt/240|Microsoft Office Binder File for Windows|97-2000|<27/07/2016 would have been extension only. name update|
|fmt/244|Keyhole Markup Language (XML)| |<04/01/2012 would have been extension only. <01/02/2010 - name update|
|fmt/247|Microsoft Works Spreadsheet for Windows|4.0a|Deprecated as of update v84 - 21/01/2016|
|fmt/248|Microsoft Works Word Processor Windows|4.0a|Deprecated as of update v66 - 18/12/2012|
|fmt/250|Microsoft Works Spreadsheet for Windows|4.5|Deprecated as of update v84 - 21/01/2016|
|fmt/251|Microsoft Works Word Processor Windows|4.5|Deprecated as of update v66 - 18/12/2012|
|fmt/253|Microsoft Works Spreadsheet for Windows|4.5a|Deprecated as of update v84 - 21/01/2016|
|fmt/254|Microsoft Works Word Processor Windows|4.5a|Deprecated as of update v66 - 18/12/2012|
|fmt/257|Microsoft Works Spreadsheet for Windows|2000|Deprecated as of update v84 - 21/01/2016|
|fmt/258|Microsoft Works Word Processor 5-6| |<18/12/2012 would have been extension only. <11/06/2012 - name update|
|fmt/259|Microsoft Works Database for DOS|3|fmt/259 should be periodically recharacterized as extension only|
|fmt/262|Microsoft Works Spreadsheet for DOS|3|Deprecated as of update v84 - 21/01/2016|
|fmt/263|Microsoft Works Spreadsheet for DOS|3a|Deprecated as of update v84 - 21/01/2016|
|fmt/264|Microsoft Works Spreadsheet for DOS|3b|Deprecated as of update v84 - 21/01/2016|
|fmt/265|Microsoft Works Word Processor DOS|3|Deprecated as of update v66 - 18/12/2012|
|fmt/266|Microsoft Works Word Processor DOS|3a|Deprecated as of update v66 - 18/12/2012|
|fmt/267|Microsoft Works Word Processor DOS|3b|Deprecated as of update v66 - 18/12/2012|
|fmt/272|Microsoft Works Word Processor Macintosh|3|fmt/272 should be periodically recharacterized as extension only|
|fmt/273|Microsoft Works Word Processor Macintosh|4|fmt/273 should be periodically recharacterized as extension only|
|fmt/274|SPSS Output File (spv)| |<27/02/2014 would have been extension only|
|fmt/276|Acrobat PDF 1.7 - Portable Document Format|1.7|<14/02/2022 Possibly a pdf subset such as PDF/A or PDF/X - new PDF/A ID variants were introduced v101|
|fmt/278|Internet Message Format| |Should now identified as fmt/950|
|fmt/279|FLAC (Free Lossless Audio Codec)|1.2.1|LOW: <28/08/2012 - name update|
|fmt/289|WARC| |<01/10/2020 are likely to get a more specific identification outcome|
|fmt/325|EndNote Library|1-9|LOW: <29/06/2022 name update|
|fmt/335|Dreamweaver Lock File| | fmt/335 <11/06/2012 must be recharacterized due to the now-removed signature. Should be periodically recharacterized as now extension only|
|fmt/353|Tagged Image File Format| |<27/10/2021 - could be TIFF subset|
|fmt/367|ESRI World File Format| |fmt/367 should be periodically recharacterized as extension only|
|fmt/373|FoxPro Database|2.x|Most are likely to be tentative so may benefit from recharacterisation, especially if .dbf files explored in more detail|
|fmt/399|Stuffit X Archive File| |LOW: <27/02/2014 - name update|
|fmt/400|Macromedia FreeHand MX|11|LOW: <19/07/2013 - name update|
|fmt/416|Apple Core Audio Format|1|<19/07/2013 would have been extension only|
|fmt/417|Adobe Illustrator|88|<19/07/2013 would have been extension only|
|fmt/418|Adobe Illustrator|3.0 / 3.2|<19/07/2013 would have been extension only |
|fmt/419|Adobe Illustrator|4|<19/07/2013 would have been extension only|
|fmt/420|Adobe Illustrator|5.0 / 5.5|<19/07/2013 would have been extension only |
|fmt/421|Adobe Illustrator|Japan|fmt/421 should be periodically recharacterized as extension only|
|fmt/422|Adobe Illustrator|6|<19/07/2013 would have been extension only |
|fmt/423|Adobe Illustrator|7|<19/07/2013 would have been extension only |
|fmt/425|Video Object File (MPEG-2 subset)| |LOW: <11/06/2012 - name update|
|fmt/442|Microsoft Visio (generic)| |<27/10/2021 may get a more specific identification outcome|
|fmt/463|JPM (JPEG 2000 part 6)| |<25/10/2012 - name update|
|fmt/469|MS DOS Compression format (KWAJ variant)| |LOW: <10/03/2022 - name update|
|fmt/470|Asymetrix Toolbook File| |<29/06/2022 may get a more specific identification outcome|
|fmt/471|Hypertext Markup Language|5|<01/10/2020 should be recharacterized as these may get a more specific identification outcome|
|fmt/483|ePub format| |<01/05/2013 would have been extension only|
|fmt/497|Wireless Bitmap| |fmt/497 Should be periodically recharacterized as extension only, however this is unlikely to get a new identification outcome|
|fmt/503|AppleDouble Resource Fork|2|LOW: <27/09/2016 - name update|
|fmt/527|Broadcast WAVE|2 Generic|<18/02/2015 must be recharacterized as these will now have a non-generic identification|
|fmt/551|Adobe InDesign Document|CS5|<10/03/2022 could be version 5.5 instead|
|fmt/585|MPEG-2 Transport Stream| |LOW: <17/07/2014 - name update|
|fmt/609|Microsoft Word (Generic)|6.0-2003|<17/12/2015 may be more specific format subsets (template, password protected) introduced in signature update 83|
|fmt/639|Stuffit Archive File|5|LOW: <27/10/2021 - name update|
|fmt/646|Apple iWork Keynote|9|<17/09/2018 may have had issue identifying due to erroneous whitespace so could have been extension only|
|fmt/651|QuarkXPress Project|10|signature was incorrect 21/01/2020 to 27/10/2021 so any fmt/651 that were characterized when v96 or v97 were in use will need to be recharacterized|
|fmt/657|Open XML Paper Specification| |<08/03/2017 could be specific format subset|
|fmt/667|Photoshop Curve File| |fmt/667 should be periodically recharacterized as extension only. .acv and .atf may benefit from file format research, although fmt/667 specifically is currently believed to have no viable signature|
|fmt/670|PKCS #7 Crytographic Message File| |<21/01/2020 could be alternative subset|
|fmt/701|Processing Development Environment| |fmt/701 should be periodically recharacterized as extension only|
|fmt/720|MBOX| |fmt/720 should be periodically recharacterized as extension only, but unlikely to result in new identification.|
|fmt/729|SQLite Database File Format|3|<29/06/2022 may be more specific subset of sqlite|
|fmt/737|ClarisWorks|2-3 (generic)|<21/01/2016 could be more specific format|
|fmt/754|Microsoft Word Document (Password Protected)|97-2003|LOW: <28/06/2016 - name update|
|fmt/769|Adobe Flash|23|17/12/2015> and <21/01/2016 should be recharacterized as may be fmt/768|
|fmt/770|Adobe Flash|24|17/12/2015> and <21/01/2016 should be recharacterized as may be fmt/766|
|fmt/806|Level 5 MAT-file format (MATLAB)|Level 5|LOW: <15/12/2021 - name update|
|fmt/807|HDF5| |<25/07/2017 could have more specific identification outcome|
|fmt/817|JSON Data Interchange Format| |<21/01/2020 should be recharacterized as may be Tweet JSON fmt/1311|
|fmt/818|YAML| |fmt/818 should be periodically recharacterized as extension only, although are extremely unlikely to result in alternative outcome|
|fmt/825|Apple iWork Numbers|Generic|fmt/825 should be periodically recharacterized as extension only. May benefit from file format research into further iWork formats|
|fmt/865|STL (Standard Tessellation Language) Binary| |fmt/865 Should be periodically recharacterized as extension only|
|fmt/866|Apple Safari Webarchive| |<21/01/2020 would have been extension only|
|fmt/870|Perl Script| |fmt/870 should be periodically recharacterized as extension only, although unlikely to result in alternative outcome|
|fmt/875|RDF/XML| |fmt/875 should be periodically recharacterized as extension only, however is unlikely to result in alternative ID|
|fmt/876|Pagemaker Document (Generic)| |<29/06/2022 could have specific subset|
|fmt/879|Fortran| |fmt/879 should be periodically recharacterized as extension only, but unlikely to result in new identification.|
|fmt/884|AXD HTTP Handler File| |fmt/884 should be periodically recharacterized as extension only|
|fmt/885|BASIC File| |fmt/885 should be periodically recharacterized as extension only, but unlikely to result in new identification.|
|fmt/886|HTML Components| |fmt/886 should be periodically recharacterized as extension only, but unlikely to result in new identification.|
|fmt/938|Python Script File| |fmt/938 should be periodically recharacterized as extension only, although are extremely unlikely to result in alternative outcome|
|fmt/941|Back Up File| |fmt/941 should be periodically recharacterized as extension only|
|fmt/949|WordPerfect|4.0/4.1/4.2|fmt/949 should be periodically recharacterized as extension only. It isn't currently possible to create a signature for this format|
|fmt/978|3DS Max| |<27/10/2021 could be alternative format subset|
|fmt/984|Binary Property List| |<21/01/2020 may have a more specific outcome|
|fmt/991|SHA256 File| |fmt/991 should be periodically recharacterized as extension only, however these are unlikely to result in anything better|
|fmt/993|MD5 File| |fmt/993 should be periodically recharacterized as extension only, however these are unlikely to result in anything better|
|fmt/1062|Hasselblad 3FR Raw Image| |fmt/1062 must be recharacterized - May result in fmt/353 currently. It would be beneficial to implement a new signature for fmt/1062|
|fmt/1087|FAT Disk Image| |<14/02/2022 could be fmt/1609 exFAT|
|fmt/1088|Visual Basic (VB) File| |fmt/1088 should be periodically recharacterized as extension only, although unlikely to result in alternative outcome|
|fmt/1089|VBScript (VBS) File| |fmt/1089 should be periodically recharacterized as extension only, although are extremely unlikely to result in alternative outcome|
|fmt/1119|Jupyter Python Notebook| |fmt/1119 should be periodically recharacterized as extension only, but unlikely to result in new identification.|
|fmt/1149|Markdown| |fmt/1149 should be periodically recharacterized as extension only, although are extremely unlikely to result in alternative outcome|
|fmt/1218|SubRip Subtitle File| |fmt/1218 should be periodically recharacterized as extension only|
|fmt/1229|Sibelius Sound Set Definition| |fmt/1229 should be periodically recharacterized as extension only|
|fmt/1253|ESRI Code Page File| |fmt/1253 should be periodically recharacterized as extension only|
|fmt/1257|AutoCAD Temporary File| |fmt/1257 should be periodically recharacterized as extension only, however is unlikely to ID as anything else|
|fmt/1369|Error File| |fmt/1369 should be periodically recharacterized as extension only, but unlikely to result in new identification.|
|fmt/1423|HP TRIM Outlook Saved Message File| |fmt/1423 should be periodically recharacterized as extension only|
|fmt/1427|MacDraw|II|signature currently overlaps with x-fmt/80 and correction is needed|
|fmt/1600|ESRI ArcInfo DAT File (Internal)| |This extension-only entry is too specific. .dat should have a more generic PUID and a request has been made to the PRONOM team|
|x-fmt/1|Microsoft Word for Macintosh Document|3|<15/07/2011 would have been extension only. Name update|
|x-fmt/2|Microsoft Word for Macintosh Document|6|Deprecated as of v84 21/01/2016. Previously tentative (extension) ID only  - BUT care should be taken so that each file is only recharacterized once, not once per PUID.|
|x-fmt/6|FoxPro Database|2|x-fmt/6 should be periodically recharacterized as extension only. .dbf has a clutch of formats without signature so may benefit from file format research|
|x-fmt/7|FoxPro Database|2.5|x-fmt/7 should be periodically recharacterized as extension only. .dbf has a clutch of formats without signature so may benefit from file format research|
|x-fmt/8|dBASE Database|II|Most are likely to be tentative so may benefit from recharacterisation, especially if .dbf files explored in more detail|
|x-fmt/9|dBASE Database|III|<06/12/2010 would have been extension only |
|x-fmt/10|dBASE Database|IV|Most are likely to be tentative so may benefit from recharacterisation, especially if .dbf files explored in more detail|
|x-fmt/12|Write for Windows Document|3|<21/03/2012 would have been extension only|
|x-fmt/13|Tab-separated values| |x-fmt/13 should be periodically recharacterized as extension only, although unlikely to result in alternative outcome|
|x-fmt/17|Microsoft Excel Template|97-2003|<17/09/2018 would have been extension only|
|x-fmt/18|Comma Separated Values| |x-fmt/18 should be periodically recharacterized as extension only, however is unlikely to identify as anything other than CSV|
|x-fmt/19|3D Studio| |<06/12/2010 would have been extension only|
|x-fmt/20|Adobe Illustrator|1.0 / 1.1|<19/07/2013 would have been extension only. <11/06/2012 name update|
|x-fmt/21|7-bit ANSI Text| |x-fmt/21 should be periodically recharacterized as extension only|
|x-fmt/22|7-bit ASCII Text| |x-fmt/22 should be periodically recharacterized as extension only|
|x-fmt/23|Microsoft Excel Backup| |x-fmt/23 should be periodically recharacterized as extension only|
|x-fmt/25|OS/2 Bitmap|1|Deprecated as of update v51 - 15/07/2011|
|x-fmt/28|CALS Compressed Bitmap| |<06/12/2010 would have been extension only|
|x-fmt/29|CorelDraw Drawing|6|<06/12/2010 would have been extension only|
|x-fmt/31|CorelDraw Compressed Drawing|1|<01/10/2020 would have been extension only. Name update|
|x-fmt/32|Harvard Graphics Chart|3|<15/07/2011 would have been extension only|
|x-fmt/36|CorelDraw Compressed Drawing|2|<01/10/2020 would have been extension only|
|x-fmt/37|AutoCAD Colour-Dependant Plot Style Table| |<06/12/2010 would have been extension only|
|x-fmt/40|AutoCAD dbConnect Template Set| |x-fmt/40 should be periodically recharacterized as extension only. .dbt may benefit from file format research|
|x-fmt/42|Wordperfect Secondary File|5|This is tentative (extension) ID - BUT care should be taken so that each file is only recharacterized once, not once per PUID|
|x-fmt/43|Wordperfect Secondary File|5.1/5.2|This is tentative (extension) ID - BUT care should be taken so that each file is only recharacterized once, not once per PUID|
|x-fmt/47|Micrografx Draw|1-2|<21/01/2020 would have been extension only. Name update|
|x-fmt/49|AutoCAD Design Web Format|6|<28/08/2012 - name update. <06/12/2010 would have been extension only|
|x-fmt/51|AutoCAD Drawing Template| |x-fmt/51 should be periodically recharacterized as extension only. .dwt may benefit from file format research|
|x-fmt/52|Drawing Interchange Format Style Extract| |x-fmt/52 should be periodically recharacterized as extension only. .dxx may benefit from file format research|
|x-fmt/53|Macromedia Freehand|4 & 5|<19/07/2013 would have been extension only. <27/10/2021 - name update|
|x-fmt/54|AutoCAD Font Mapping Table| |x-fmt/54 should be periodically recharacterized as extension only. .fmp may benefit from file format research|
|x-fmt/56|Kodak FlashPix Image| |<26/02/2013 would have been extension only|
|x-fmt/60|AutoCAD Linetype Definition File| |x-fmt/60 should be periodicaly recharacterized as extension only. .lin may benefit from file format research|
|x-fmt/62|Log File| |x-fmt/62 should be periodically recharacterized as extension only, however these are unlikely to result in anything better if they are just LOG files|
|x-fmt/63|AutoLISP File| |x-fmt/63 should be periodically recharacterized as extension only|
|x-fmt/66|Microsoft Access Database|2|LOW: <01/04/2010 would have been extension only|
|x-fmt/75|Microsoft Outlook Personal Address Book| |<15/07/2011 would have been extension only|
|x-fmt/76|CorelDraw Pattern| |x-fmt/76 should be periodically recharacterized as extension only. May benefit from file format research.|
|x-fmt/77|AutoCAD Plot Configuration File|R14|x-fmt/77 should be periodically recharacterized as extension only. .pc2 may benefit from file format research.|
|x-fmt/79|AutoCAD Plot Configuration File|1.0-R13|x-fmt/79 should be periodically recharacterized as extension only. .pcp may benefit from file format research.|
|x-fmt/80|Macintosh PICT Image|1|signature currently overlaps with fmt/1427 and correction is needed. <19/07/2013 identification would have been extension only, or signature was too liberal. |
|x-fmt/81|Inkwriter/Notetaker Template| |x-fmt/81 should be periodically recharacterized as extension only. .pdt may benefit from file format research|
|x-fmt/82|Lotus 1-2-3 Chart| |<15/07/2011 would have been extension only|
|x-fmt/83|Hewlett Packard Vector Graphic Plotter File| | x-fmt/83 should be periodically recharacterized as extension only. .plt may benefit from file format research|
|x-fmt/87|Microsoft Powerpoint Presentation Show|97-2003|x-fmt/87 should be periodically recharacterized as extension only|
|x-fmt/88|Microsoft Powerpoint Presentation|4|LOW: <17/07/2014 - name update|
|x-fmt/89|Freelance File|1.0-2.1| x-fmt/89 should be periodically recharacterized as extension only. .pre may benefit from file format research|
|x-fmt/90|Microsoft Print File| | x-fmt/90 should be periodically recharacterized as extension only. .prn may benefit from file format research|
|x-fmt/93|Postscript Support File| |x-fmt/93 should be periodically recharacterized as extension only|
|x-fmt/95|Inkwriter/Notetaker Document| |<19/07/2013 would have been extension only|
|x-fmt/98|AutoCAD ACIS Export File| |x-fmt/98 should be periodically recharacterized as extension only. .sat may benefit from file format research|
|x-fmt/99|Schedule+ Contacts| |x-fmt/99 should be periodically recharacterized as extension only. .scd may benefit from file format research|
|x-fmt/100|AutoCAD Script| |x-fmt/100 should be periodically recharacterized as extension only. May benefit from file format research.|
|x-fmt/102|3D Studio Shapes| |x-fmt/102 should be periodically recharacterized as extension only. May benefit from file format research.|
|x-fmt/103|AutoCAD Compiled Shape/Font File| |<06/12/2010 would have been extension only|
|x-fmt/104|AutoCAD Slide Library| |<06/12/2010 would have been extension only|
|x-fmt/105|AutoCAD Slide| |<06/12/2010 would have been extension only|
|x-fmt/106|Microsoft Symbolic Link (SYLK) File| |<21/03/2012 would have been extension only|
|x-fmt/107|AutoCAD Named Plot Style Table| |<06/12/2010 would have been extension only|
|x-fmt/108|STL (Standard Tessellation Language) ASCII| |<21/03/2012 would have been extension only|
|x-fmt/111|Plain Text File| |x-fmt/111  should be periodically recharacterized as extension only, however is unlikely to ID as anything other than plain text|
|x-fmt/113|Microsoft Visio Drawing|5|<11/06/2012 needs recharacterising as the signature has fundamentally changed|
|x-fmt/114|Lotus 1-2-3 Worksheet|2|<15/07/2011 would have been extension only|
|x-fmt/115|Lotus 1-2-3 Worksheet|3|<15/07/2011 would have been extension only|
|x-fmt/116|Lotus 1-2-3 Worksheet|4-5|<15/07/2011 would have been extension only. <25/10/2012 name update|
|x-fmt/117|Lotus 1-2-3 Worksheet|1|<28/08/2012 slim chance of identifying as MS Works Spreadsheet|
|x-fmt/118|Microsoft Works Spreadsheet|2|Deprecated as of update v84 - 21/01/2016|
|x-fmt/119|Windows Metafile Image| |LOW: <21/03/2012 - name update|
|x-fmt/120|Microsoft Works for Windows|4|x-fmt/120 should be periodicaly recharacterized as extension only|
|x-fmt/121|Quattro Pro Spreadsheet for DOS|1-4|<28/08/2012 would have been extension only. <21/01/2016 name update|
|x-fmt/122|Quattro Pro Spreadsheet for DOS|5|<28/08/2012 would have been extension only. <21/01/2016 name update|
|x-fmt/125|Microsoft Excel Toolbar| |x-fmt/125 should be periodically recharacterized as extension only. .xlb may benefit from file format research|
|x-fmt/128|Microsoft Excel Workspace| |x-fmt/128 should be periodically recharacterized as extension only|
|x-fmt/129|Microsoft Word for Macintosh Document|X|Deprecated as of update v84 - 21/01/2016|
|x-fmt/131|Stationery for Mac OS X| |x-fmt/131 should be periodically recharacterized as extension only|
|x-fmt/132|Speller Custom Dictionary| |x-fmt/132 should be periodically recharacterized as extension only. .dlc may benefit from file format research|
|x-fmt/133|Speller Exclude Dictionary| |x-fmt/133 should be periodically recharacterized as extension only. .dic may benefit from file format research|
|x-fmt/134|AutoCAD Device-Independent Binary Plotter File| |x-fmt/134 should be periodically recharacterized as extension only. May benefit from file format research.|
|x-fmt/135|Audio Interchange File Format|1.3|x-fmt/135 must be recharacterized as these will become fmt/414 - x-fmt/135 was deprecated in v65 25/10/2012|
|x-fmt/137|Electronic Arts Music| |<19/07/2013 would have been extension only|
|x-fmt/138|Active Server Page| |x-fmt/138 should be periodically recharacterized as extension only, although are extremely unlikely to result in alternative outcome|
|x-fmt/144|Corel Photo-Paint Image| |<28/06/2016 would have been extension only (2 out of 3 signatures weren't properly applied between v83 and v85)|
|x-fmt/146|Scitex Continuous Tone Bitmap| |<21/03/2012 would have been extension only|
|x-fmt/147|Paradox Database Table|7|<15/07/2011 would have been extension only|
|x-fmt/150|Visual FoxPro Database Container File| |<04/01/2012 would have been extension only|
|x-fmt/151|Micrografx Designer| |<27/02/2014 would have been extension only|
|x-fmt/152|Digital Video| | x-fmt/152 should be periodically recharacterized as extension only. .dv may benefit from file format research|
|x-fmt/153|Microsoft Windows Enhanced Metafile|1|<15/07/2011 would have been extension only|
|x-fmt/155|AutoCAD Film Roll| |x-fmt/155 should be periodically recharacterized as extension only. .flm may benefit from file format research|
|x-fmt/156|Ventura Publisher| | x-fmt/156 should be periodically recharacterized as extension only.  .gen may benefit from file format research|
|x-fmt/157|Interchange File| |<17/09/2018 could be a more specific subset|
|x-fmt/159|GEM Image| |<06/12/2010 would have been extension only|
|x-fmt/160|Java Servlet Page| |x-fmt/160 should be periodically recharacterized as extension only|
|x-fmt/161|MacPaint Image|1|<01/10/2020 would have been extension only|
|x-fmt/162|Adobe FrameMaker Interchange Format| |<06/12/2010 would have been extension only|
|x-fmt/165|Kodak PhotoCD Image|1|Deprecated as of update v67 - 26/02/2013|
|x-fmt/167|Adobe PhotoDeluxe| |x-fmt/167 should be periodically recharacterized as extension only. It seems possible that there may be a crossover with Adobe Photoshop|
|x-fmt/169|PHP Script Page| |x-fmt/169  should be periodically recharacterized as extension only, however unlikely to identify as anything else|
|x-fmt/171|Inset Systems Bitmap| |x-fmt/171 should be periodically recharacterized as extension only. .pix may benefit from file format research|
|x-fmt/173|PageMaker Document|5|<29/06/2022 would have been extension only|
|x-fmt/175|MacPaint Graphics| | x-fmt/175 should be periodically recharacterized as extension only. .pnt may benefit from file format research|
|x-fmt/182|QuarkXPress Data File| |<27/10/2021 may have a more specific outcome|
|x-fmt/183|RealAudio Metafile| |<16/01/2009 would have been extension only|
|x-fmt/184|Sun Raster Image| |<21/03/2012 would have been extension only|
|x-fmt/185|Raw Bitmap| |x-fmt/185 should be periodically recharacterized as extension only|
|x-fmt/186|Silicon Graphics RGB File| |Deprecated as of update v84 - 21/01/2016|
|x-fmt/189|SDSC Image Tool Run-Length Encoded Bitmap| |x-fmt/189 should be periodically recharacterized as extension only. .rle may benefit from file format research|
|x-fmt/193|Unisys (Sperry) System Data File| |x-fmt/193 should be periodically recharacterized as extension only. .sdf may benefit from file format research|
|x-fmt/194|IRIS Graphics| |Deprecated as of update v58 - 21/03/2012|
|x-fmt/195|Standard Generalized Markup Language| |x-fmt/195 should be periodically recharacterized as extension only|
|x-fmt/196|NeXt Sound| |Deprecated as of update v58 - 21/03/2012|
|x-fmt/197|DataFlex Query Tag Name| | x-fmt/197 should be periodically recharacterized as extension only. .tag may benefit from file format research|
|x-fmt/198|Pagemaker TableEditor Graphics| |x-fmt/198 should be periodically recharacterized as extension only. .tbl may benefit from file format research|
|x-fmt/200|PageMaker Time Stamp File|4|x-fmt/200 should be periodically recharacterized as extension only. .tym may benefit from file format research|
|x-fmt/202|Corel Wavelet Compressed Bitmap| |<21/01/2020 would have been extension only|
|x-fmt/203|WordPerfect for Windows Document|5.2|x-fmt/203 should be periodically recharacterized as extension only|
|x-fmt/204|Microsoft Word for Windows Macro| |x-fmt/204 should be periodically recharacterized as extension only. .wpm may benefit from file format research|
|x-fmt/208|X-Windows Pixmap Image|X10|<21/03/2012 would have been extension only. Name update|
|x-fmt/210|XYWrite Document| |x-fmt/210 should be periodically recharacterized as extension only|
|x-fmt/212|Lotus 1-2-3 Worksheet|5|Deprecated Signature update 65 - 25/10/2012|
|x-fmt/213|Quicken Data File| | x-fmt/213 should be periodically recharacterized as extension only. May benefit from file format research|
|x-fmt/219|Internet Archive|1|<21/03/2012 lacked a version number so should be recharacterized as could be 1.0 or 1.1|
|x-fmt/220|Applixware Spreadsheet| |<06/12/2010 would have been extension only|
|x-fmt/221|MapBrowser/MapWriter Vector Map Data| |<15/07/2011 would have been extension only|
|x-fmt/222|CD Audio| |<04/01/2012 would have been extension only|
|x-fmt/223|Autodesk Animator CEL File Format| |<06/12/2010 would have been extension only|
|x-fmt/224|Cascading Style Sheet| | x-fmt/224 identified between 05/04/2011 and 15/07/2011 should be recharacterized as the identification mechanism during this period was flawed and extremely prone to false-positive|
|x-fmt/226|ESRI Arc/Info Export File| |<06/12/2010 would have been extension only|
|x-fmt/227|Geography Markup Language| |<25/07/2017 could be more specific version|
|x-fmt/230|MIDI Audio| |<06/12/2010 would have been extension only|
|x-fmt/231|ESRI MapInfo Export File| |<06/12/2010 would have been extension only|
|x-fmt/233|Paint Shop Pro Image|3|<15/07/2011 would have been extension only|
|x-fmt/234|Paint Shop Pro Image|5|<15/07/2011 would have been extension only|
|x-fmt/235|ESRI Arc/View ShapeFile| |<03/08/2010 would have been extension only |
|x-fmt/236|WordStar for MS-DOS Document|5.5|<21/03/2012 would have been extension only|
|x-fmt/238|Microsoft Access Database|95|<01/04/2010 would have been extension only|
|x-fmt/239|Microsoft Access Database|97|<01/04/2010 would have been extension only|
|x-fmt/240|Microsoft Access Database|2000|<21/01/2020 very small chance of alternative identification|
|x-fmt/241|Microsoft Access Database|2002|<01/04/2010 would have been extension only|
|x-fmt/242|Microsoft FoxPro Database|2.6|x-fmt/242 should be periodically recharacterized as extension only. .dbf has a clutch of formats without signature so may benefit from file format research|
|x-fmt/243|Microsoft Project|4|<27/10/2021 could be alternative MPP version|
|x-fmt/244|Microsoft Project|95|<27/10/2021 would have been extension only|
|x-fmt/245|Microsoft Project|98|<14/01/2011 would have been extension only|
|x-fmt/246|Microsoft Project|2000|x-fmt/246 must be recharacterized as this was deprecated at Signature update 84 - 21/01/2016|
|x-fmt/247|Microsoft Project|2000-2003|<14/01/2011 would have been extension only. <11/06/2012 name update|
|x-fmt/248|Microsoft Outlook Personal Folders (ANSI)|1997-2002|LOW: <22/10/2009 - name update|
|x-fmt/250|Microsoft Outlook Personal Folders| |Deprecated as of update v22 - 22/10/2009|
|x-fmt/251|Microsoft Outlook Personal Folders| |Deprecated as of update v22 - 22/10/2009|
|x-fmt/252|Microsoft Publisher|2|<14/01/2011 would have been extension only|
|x-fmt/253|Microsoft Publisher|95|<14/01/2011 would have been extension only|
|x-fmt/254|Microsoft Publisher|97|<27/10/2021 would have been extension only|
|x-fmt/255|Microsoft Publisher|98|<27/10/2021 would have been extension only|
|x-fmt/256|Microsoft Publisher|2000|<27/10/2021 would have been extension only|
|x-fmt/258|Microsoft Visio Drawing|2000-2002|<11/06/2012 should be recharacterized as this was previously a non-specific identification|
|x-fmt/259|Microsoft Visio Drawing|2002|<11/06/2012 needs recharacterising as the signature has fundamenty changed|
|x-fmt/263|ZIP Format| |<29/06/2022, however x-fmt/263 is a special case as it is one of the triggers for container ID. Theoretically it should be recharacterized with each container update that includes a Zip trigger, however because zip is very popular as an archival container any recharacterisation of zip should be carefully considered|
|x-fmt/264|RAR Archive|2|<21/03/2012 would have been extension only. name update|
|x-fmt/265|Tape Archive Format| |<16/03/2010 would have been extension only|
|x-fmt/266|GZIP Format| |fmt/1671, introduced in v105 is an alternative .z extension, so any extension-only x-fmt/266 from 26/09/2007 to 29/06/2022 should be recharacterized idey|
|x-fmt/269|ZOO Compressed Archive| |<21/03/2012 would have been extension only|
|x-fmt/270|OS/2 Bitmap|2|<15/07/2011 would have been extension only|
|x-fmt/271|dBASE Database|III+|Most are likely to be tentative so may benefit from recharacterisation, especially if .dbf files explored in more detail|
|x-fmt/272|dBASE Database|V|x-fmt/272 should be periodically recharacterized as extension only. .dbf has a clutch of formats without signature so may benefit from file format research|
|x-fmt/273|Microsoft Word for MS-DOS Document|3|Deprecated as of v105 29/06/2022. Previously tentative (extension) ID only  - BUT care should be taken so that each file is only recharacterized once, not once per PUID.|
|x-fmt/274|Microsoft Word for MS-DOS Document|1.x - 4.0|<21/03/2012 would have been extension only|
|x-fmt/275|Microsoft Word for MS-DOS Document|5.0 - 5.4|<21/03/2012 would have been extension only|
|x-fmt/276|Microsoft Word for MS-DOS Document|5.5|<21/03/2012 would have been extension only|
|x-fmt/279|MPEG 1/2 Audio Layer 3 Streaming| |x-fmt/279 should be periodically recharacterized as extension only, but is unlikely to ID as anything else.|
|x-fmt/281|Extensible Stylesheet Language| |x-fmt/281 should be periodically recharacterized as extension only although this is highly unlikely to result in any changes|
|x-fmt/282|8-bit ANSI Text| |x-fmt/282 should be periodically recharacterized as extension only. .ans may benefit from file format research|
|x-fmt/283|8-bit ASCII Text| | x-fmt/283 should be periodically recharacterized as extension only. .asc may benefit from file format research|
|x-fmt/285|IBM DisplayWrite Revisable Form Text File| |x-fmt/285 should be periodically recharacterized as extension only. .rft may benefit from file format research|
|x-fmt/286|DEC Data Exchange File| |x-fmt/286 should be periodically recharacterized as extension only. .dx may benefit from file format research|
|x-fmt/287|DEC WPS Plus Document| |x-fmt/287 should be periodically recharacterized as extension only. .wpl may benefit from file format research|
|x-fmt/290|AMI Draw Vector Image| |<06/12/2010 would have been extension only|
|x-fmt/291|CorelDraw Drawing|7|<06/12/2010 would have been extension only|
|x-fmt/292|CorelDraw Drawing|8|<06/12/2010 would have been extension only|
|x-fmt/297|Paint Shop Pro Image|6|<15/07/2011 would have been extension only. <11/06/2012 name update|
|x-fmt/298|Paint Shop Pro Image|7|<15/07/2011 would have been extension only.|
|x-fmt/302|Adobe FrameMaker Document|8|<06/12/2010 would have been extension only. name update|
|x-fmt/307|Paradox Database Memo Field (Binary Large Object)| |<15/07/2011 would have been extension only|
|x-fmt/308|Btrieve Database|5.1|x-fmt/308 should be periodically recharacterized as extension only. .btr may benefit from file format research|
|x-fmt/310|CorelCHART Document| |x-fmt/310 should be periodically recharacterized as extension only. .cch may benefit from file format research|
|x-fmt/314|Digital Terrain Elevation Data| |<06/12/2010 would have been extension only|
|x-fmt/315|Document Type Definition| | x-fmt/315 should be periodically recharacterized as extension only, however these are unlikely to result in anything better if they are just DTD files|
|x-fmt/318|FileMaker Pro Database|3|<26/02/2013 would have been extension only|
|x-fmt/319|FileMaker Pro Database|5|<26/02/2013 would have been extension only|
|x-fmt/324|Harvard Graphics Presentation|2|<15/07/2011 would have been extension only|
|x-fmt/326|Hewlett Packard AdvanceWrite Text File| |x-fmt/326 should be periodically recharacterized as extension only. .aw may benefit from file format research|
|x-fmt/328|InterBase Database| |x-fmt/328 should be periodically recharacterized as extension only. .gdb may benefit from file format research|
|x-fmt/329|Interleaf Document| |This is tentative (extension) ID - BUT care should be taken so that each file is only recharacterized once, not once per PUID|
|x-fmt/331|Lotus 1-2-3 Spreadsheet Formatting File|2.3-2.4|<15/07/2011 would have been extension only. name update|
|x-fmt/332|Lotus 1-2-3 Spreadsheet Formatting File|3|x-fmt/332 should be periodically recharacterized as extension only. .fm3 may benefit from file format research|
|x-fmt/333|Lotus Approach View File|97|x-fmt/333 should be periodically recharacterized as extension only. May benefit from file format research|
|x-fmt/336|Lotus Notes Database|2|x-fmt/336 should be periodically recharacterized as extension only. May benefit from file format research|
|x-fmt/337|Lotus Notes Database|3|x-fmt/337 should be periodically recharacterized as extension only. May benefit from file format research|
|x-fmt/338|Lotus Notes Database|4|x-fmt/338 should be periodically recharacterized as extension only. .nsf and .ns4 may benefit from file format research|
|x-fmt/340|Lotus WordPro Document|96|<05/04/2011 would have been extension only. <15/07/2011 name update|
|x-fmt/341|Macromedia Director|PC|<08/02/2011 would have been extension only|
|x-fmt/342|Microsoft FoxPro Memo| |LOW: <04/01/2012 would have been extension only|
|x-fmt/343|Microsoft Visual FoxPro Table| |x-fmt/343 should be periodically recharacterized as extension only. .dbx may benefit from file format research|
|x-fmt/348|Multipage Zsoft Paintbrush Bitmap Graphics| |<15/07/2011 would have been extension only|
|x-fmt/349|Nota Bene Text File| | x-fmt/349 should be periodically identified as have only ever held tentative identification. both .nb and Nota Bene May benefit from file format research|
|x-fmt/351|PageMaker Document|3|x-fmt/351 should be periodically recharacterized as extension only. .pm3 may benefit from file format research|
|x-fmt/353|Professional Write Text File| |x-fmt/353 should be periodically recharacterized as extension only. .pw may benefit from file format research|
|x-fmt/358|Silicon Graphics Graphics File| |Deprecated as of update v58 - 21/03/2012|
|x-fmt/359|StarOffice Calc|5.x|<17/12/2015 would have been extension only|
|x-fmt/362|StratGraphics Data File| |x-fmt/362 should be periodically recharacterized as extension only|
|x-fmt/363|SuperCalc Spreadsheet|4|<21/03/2012 would have been extension only|
|x-fmt/364|SuperCalc Spreadsheet|5|<21/03/2012 would have been extension only|
|x-fmt/365|TeX Binary File| |x-fmt/365 should be periodically recharacterized as extension only|
|x-fmt/367|Truevision TGA Bitmap|1|<21/01/2016 could get alternative ID|
|x-fmt/369|Vista Pro Graphics| |x-fmt/369 should be periodically recharacterized as extension only. .dem may benefit from file format research|
|x-fmt/374|CorelDraw Drawing|9|<06/12/2010 would have been extension only|
|x-fmt/375|CorelDraw Drawing|10|<06/12/2010 would have been extension only|
|x-fmt/377|Paint Shop Pro Image|4|<15/07/2011 would have been extension only|
|x-fmt/378|CorelDraw Drawing|11|<06/12/2010 would have been extension only|
|x-fmt/379|CorelDraw Drawing|3|<28/08/2012 would have been extension only|
|x-fmt/380|dBASE for Windows database|5|x-fmt/380 should be periodically recharacterized as extension only. .dbf has a clutch of formats without signature so may benefit from file format research|
|x-fmt/381|Dia Graphics Format| |x-fmt/381 should be periodically recharacterized as extension only. May benefit from file format research|
|x-fmt/384|Quicktime| |<17/12/2015 could be a more specific identification outcome as ProRes or MPEG4 (from 23/09/2014)|
|x-fmt/385|MPEG-1 Program Stream| |<23/09/2014 should be recharacterized as they may be fmt/425, or <17/07/2014 as they may be x-fmt/386|
|x-fmt/386|MPEG-2 Program Stream| |<23/09/2014 should be recharacterized as they may be fmt/425, or <17/07/2014 as they may clash with x-fmt/385|
|x-fmt/387|Exchangeable Image File Format (Uncompressed)|2.2|<25/07/2017 - very small possibility of alternative TIFF subset|
|x-fmt/388|Exchangeable Image File Format (Uncompressed)|2.1|<25/07/2017 - very small possibility of alternative TIFF subset|
|x-fmt/392|JP2 (JPEG 2000 part 1)| |<28/08/2012 - could be other format in JPEG 2000 family|
|x-fmt/399|Exchangeable Image File Format (Uncompressed)|2|<25/07/2017 may get a more specific identification outcome as an alternative TIFF derivative|
|x-fmt/400|StarOffice Writer|5.x|<17/12/2015 would have been extension only|
|x-fmt/402|StarOffice Draw|5.2|Deprecated as of update v83 - 17/12/2015|
|x-fmt/403|StarOffice Writer|5.2|Deprecated as of update v83 - 17/12/2015|
|x-fmt/404|StarOffice Calc|5.2|Deprecated as of update v83 - 17/12/2015|
|x-fmt/405|StarOffice Impress|5.2|Deprecated as of update v83 - 17/12/2015|
|x-fmt/406|PostScript|2|<19/07/2013 could be adobe illustrator instead|
|x-fmt/408|PostScript|3|<19/07/2013 could be adobe illustrator instead|
|x-fmt/409|MS-DOS Executable| |<28/06/2016 may have a more specific outcome|
|x-fmt/410|Windows New Executable| |<28/06/2016 may have a more specific outcome|
|x-fmt/411|Windows Portable Executable| |<28/06/2016 is extremely likely to identify as more specific version|
|x-fmt/412|Java Archive Format| |LOW: <06/07/2012 could be alternative format, but unlikely|
|x-fmt/413|Batch file (executable)| |x-fmt/413 should be periodically recharacterized as extension only, however these are unlikely to result in anything better if they are just .bat files|
|x-fmt/414|Windows Cabinet File| |<27/10/2021 could be more specific MSCF subtype|
|x-fmt/416|BinHex Binary Text| |<06/12/2010 would have been extension only. Name update|
|x-fmt/418|Icon File Format| |<05/04/2011 would have been extension only|
|x-fmt/419|DVD data file and backup data file| |<28/08/2012 would have been extension only. Name update|
|x-fmt/420|Windows Setup File| |<05/04/2011 would have been extension only|
|x-fmt/421|Text Configuration file| |x-fmt/421 should be periodically recharacterized as extension only, however these are unlikely to result in anything better if they are just ini files|
|x-fmt/422|Java language source code file| |x-fmt/422 should be periodically recharacterized as extension only although this is highly unlikely to result in any changes|
|x-fmt/423|JavaScript file| |x-fmt/423 should be periodically recharacterized as extension only, however these are unlikely to result in anything better if they are just JS files|
|x-fmt/425|Generic Library File| |x-fmt/425 should be periodically recharacterized as extension only although this is highly unlikely to result in any changes|
|x-fmt/426|License file| | x-fmt/426 should be periodically recharacterized as extension only.|
|x-fmt/427|Acrobat Language definition file| | x-fmt/427 should be periodically recharacterized as extension only. .lng may benefit from file format research|
|x-fmt/428|Microsoft Windows Shortcut| |LOW: <22/10/2009 - name update|
|x-fmt/429|MHTML| |<01/10/2020 - name update|
|x-fmt/436|CATIA Model|4|<06/12/2010 would have been extension only|
|x-fmt/437|CATIA Project|4|x-fmt/437 should be periodically recharacterized as extension only. May benefit from file format research|
|x-fmt/441|AutoCAD Database File Locking Information| |x-fmt/441 should be periodically recharacterized as extension only. .dwl may benefit from file format research|
|x-fmt/442|form*Z Project File| |<28/08/2012 needs recharacterising as it held the wrong signature|
|x-fmt/444|Revit Family Template| |x-fmt/444 should be periodically recharacterized as extension only. .rft may benefit from file format research|
|x-fmt/450|Adobe InDesign Document|Generic|<10/03/2022 could be more specific subtype|
|x-fmt/452|SketchUp Document| |Deprecated as of Signature update 65 - 25/10/2012|
|x-fmt/453|TrueType Font| |<27/09/2016 could be a more specific format that contains TrueType font. <11/06/2012 signature was extremely weak|
