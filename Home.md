# Localization Interchange Object Model

## LIOM - XLIFF - JLIFF mapping

| LIOM  | XLIFF | JLIFF |
| ------ | ------ | ------ |
| [primary root object] `LIFF` | `xliff` | `files` |
| [secondary root object] `file` | `file` | `file` |
ordered groups and units | at least one of (`group` OR `unit`) | `subfiles` array of `subfile` types OR `subgroups` array of `subgroup`|
| [optionally recursive logical root object] `group` | `group` | `subfile` type object `{ "kind": "group",...}` OR `subgroup` type object `{ "kind": "group",...}` |
| `notes` | `notes` | `notes` |
| [smallest independent fragment root object] `unit` | `unit` | `subfile` type object `{ "kind": "unit",...}` OR `subgroup` type object `{ "kind": "unit",...}` |
| `sub-unit` | `segment\|ignorable` | `subunit` type object `{ "kind": "segment",...}` \| `{ "kind": "ignorable",...}` |
| `sub-unit @segment="yes"` | `segment` |  `{ "kind": "segment",...}` |
| `sub-unit @segment="no"` | `ignorable` | `{ "kind": "ignorable",...}` |
| `source` | `source` | `source` |
| `target` | `target` | `target` |
| [character data] | [PCDATA] | `text : "text"` |
 

## Considerations on whitespace handling:
Is normalization of whitespace really an XMLism? What about HTML?
JSON always preserves. This needs to be considered on switching the pipe from XLIFF to JLIFF..
But what's the best way to handle default|preserve in LIOM?