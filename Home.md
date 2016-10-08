Welcome to the AudioTaggingDatabase wiki!

WAV audio files can hold several metadata types. These metadata types were introduced over the years into the WAV format, which is extensible by nature.

WAV is based on the Resource Interchange File Format (RIFF), and made of chunks of data. Contrary to popular misconception, adding metadata to WAV files does not break the format. Any well-behaved WAV reader is able to handle every WAV file even if it doesn't understand all the chunks it contains, in which case it simply ignores them.

Audacity uses RIFF LIST INFO and ID3 tagging. We are using TagLib (http://taglib.github.io/api/), which supports editing of the following types:

ID3v1, ID3v2, APE, FLAC, Xiph, iTunes-style MP4 and WMA tag formats.

Our software will access these and change, or in TagLib's specific feature:

"Extensible design, notably the ability to add other formats or extend current formats as a library user."
