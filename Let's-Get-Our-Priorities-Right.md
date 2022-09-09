## How PRONOM prioritization works

While a lot of file formats are [designed from the ground-up using fundamental data structures](http://exponentialdecay.co.uk/blog/genesis-of-a-file-format/), many file formats are instead based on other file formats, and simply extend base formats in some way to meet their specific need.

Indeed some file formats, such as [Extensible Markup Language (XML)](https://www.nationalarchives.gov.uk/PRONOM/fmt/101), are well suited to act as a structural format that can be extended to suit the needs of diverse types of data. XML-based formats include [Scalable Vector Graphics](https://www.nationalarchives.gov.uk/PRONOM/fmt/91) (for [vector-based images](https://en.wikipedia.org/wiki/Vector_graphics)), [Keyhole Markup Language](https://www.nationalarchives.gov.uk/PRONOM/fmt/244) (used by Google Maps), and [Music XML](https://www.nationalarchives.gov.uk/PRONOM/fmt/896) (for representing music notation).

Such a format will typically contain the core features of the 'parent' format, and will also contain the specific elements that are unique to the more specific format. This relationship can also be called a 'superset' (more general structural format) and 'subset' (more specific implementation).

PRONOM handles this by setting a _priority_ relationship between the subset and the superset. The more specific format is given priority over the more general format, since the specific format will contain features of the more general format, in addition to the features that truly define the more specific format type.

## Introducing the Video Object format

The [Video Object format (VOB)]((https://www.nationalarchives.gov.uk/PRONOM/fmt/425)) is a video format most commonly found within DVD video. If you rip a video stream from a DVD without converting the format to something like MPEG-4 you'll likely encounter these files, that will commonly have a .vob extension.

VOB is based on the MPEG Program Stream file format used by MPEG-1 and MPEG-2, but has some specific restrictions including the presence of a 'Private Stream' that PRONOM relies upon for identification purposes.

VOB files should be playable with any media player that can handle MPEG-1 & MPEG-2.

## When prioritization goes wrong

VOB was added to PRONOM in the v60 update on 11 June 2012 and the priority relationships were set as:

`x-fmt/385 MPEG-1 Video Format has priority over fmt/425 Video Object File`

`x-fmt/386 MPEG-2 Video Format has priority over fmt/425 Video Object File`

The keen-eyed among you may have spotted that in this case the more general format has been given priority over the more specific format - the wrong way around!

This was corrected in the v78 update on 23 September 2014 to:

`fmt/425 Video Object File has priority over x-fmt/385 MPEG-1 Video Format`

`fmt/425 Video Object File has priority over x-fmt/386 MPEG-2 Video Format`

## Implications for file format identification

While this error was present, any actual VOB files would have identified as either MPEG-1 or MPEG2, so any x-fmt/385 or x-fmt/386 identified using a PRONOM update older than v78 may benefit from re-identification. 

Since VOB files typically have a .vob extension, it may be more efficient to target any x-fmt/385 or x-fmt/386 that have a .vob extension, although file extensions are easily changed so this may not capture all VOB files.

## Conclusions

This is the only instance I've found where the priority was incorrectly set in this manner over 15+ years of PRONOM data being public, so this is an extremely rare occurrence. 

If using a tool such as [DROID for file format identification](https://www.nationalarchives.gov.uk/information-management/manage-information/preserving-digital-records/droid/), an error like this may be indicated if DROID reports a 'file format extension mismatch' so such warnings are always worth investigating further.