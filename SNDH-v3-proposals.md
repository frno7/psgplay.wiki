```
;---------------------------------------------------------------------------
; Extension Tags (X)
;---------------------------------------------------------------------------
; Extension tags always begin with the upper case 'X' character, and always
; end with the NUL (zero) character. They are optional, and can be ignored
; by skipping every other character in between to NUL.
; 
; Extension tags always begin with a label after 'X', consisting of at least
; one upper case character ('A'..'Z'), number character ('0'..'9') or the
; underscore character ('_'), in any combination and of any length. Any other
; character terminates the label part of the extension tag:
; 
; - If the character terminating the label is NUL, the extension tag consists
;   of the label only, and nothing more.
; - If the character terminating the label is '=', the label is followed by
;   text, which is terminated by NUL.
; - If the character terminating the label is '$', the label is followed by
;   nontext (binary) data, which is terminated by NUL. This data is
;   always quoted so that a NUL byte becomes '\' and '0' (0x5c and 0x30),
;   and '\' becomes '\' and '\' (0x5c and 0x5c).
;
; SNDH implementations are recommended to ignore, or otherwise not complain
; about extension tags they do not recognise, unless the purpose is to
; manipulate such unknown tags. It may be helpful to display unknown text
; tags, as part of other text tags used by the implementation, but that is
; entirely optional.
;
; Examples of extension tags:
;
; dc.b    'X','UTF8',0
; dc.b    'X','NOTE=Winner of some famous music competition in 1989.',0
;---------------------------------------------------------------------------

;---------------------------------------------------------------------------
; Text Character Encodings
;---------------------------------------------------------------------------
; The Atari ST character encoding[1][2] is default for all SNDH text tags.
; UTF-8 may also be used, provided that such tags are preceded by an
; XUTF8 tag, which indicates that all texts following it are UTF-8 encoded.
; 
; Further considerations:
;
; - Plain ASCII remains safe and easy to use, as such characters are encoded
;   in the same fashion in all relevant encodings.
; - Maximum use of the Atari ST character encoding is recommended, so that
;   tags that are not ASCII (having üéèåäö, for example) but still within
;   the Atari ST character set, should not be encoded as UTF-8.
; - Limiting the scope of UTF-8 is recommended, by putting such tags at the
;   end of the SNDH header, after an XUTF8 tag (which only applies to texts
;   following it).
; - Tools, emulators, databases, etc. that operate in modern UTF-8
;   environments (text terminals, web browsers, etc.) are expected to convert
;   text between UTF-8 and the Atari ST character encoding automatically,
;   as needed, in both directions.
; - Simple SNDH players may ignore the XUTF8 tag, or only support some small
;   subset of UTF-8 characters, and so may display garbled text.
;
; [1]: https://www.unicode.org/Public/MAPPINGS/VENDORS/MISC/ATARIST.TXT
; [2]: https://en.wikipedia.org/wiki/Atari_ST_character_set
;---------------------------------------------------------------------------
```