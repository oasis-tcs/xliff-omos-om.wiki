# Localization Interchange Object Model

## LIOM - XLIFF - JLIFF mapping

| LIOM  | XLIFF | JLIFF |
| ------ | ------ | ------ |
| [primary root object] `LIFF` | `xliff` | `files` |
| [secondary root object] `file` | `file` | `file` |
group of items | groups OR units | `subfiles` array of `subfile` types |
| [optionally recursive logical root object] `group` | `group` | `subfile` type object `{ "type": "group",...}` |
| `notes` | `notes` | `notes` |
| [smallest independent fragment root object] `unit` | `unit` | `subfile` type object `{ "type": "unit",...}` |
| `sub-unit` | `segment\|ignorable` | `subunit` type object `{ "type": "segment",...}` \| `{ "type": "ignorable",...}` |
| `sub-unit @segment="yes"` | `segment` |  `{ "type": "segment",...}` |
| `sub-unit @segment="no"` | `ignorable` | `{ "type": "ignorable",...}` |
| `source` | `source` | `source` |
| `target` | `target` | `target` |
| [character data] | [PCDATA] | `text : "text"` |
 

## Considerations on whitespace handling:
Is normalization of whitespace really an XMLism? What about HTML?
JSON always preserves. This needs to be considered on switching the pipe from XLIFF to JLIFF..
But what's the best way to handle default|preserve in LIOM?