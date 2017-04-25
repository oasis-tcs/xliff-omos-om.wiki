# Localization Interchange Object Model

## LIOM - XLIFF - JLIFF mapping

| LIOM  | XLIFF | JLIFF |
| ------ | ------ | ------ |
| [primary root object] `LIFF` | `xliff` | `files++` |
| [secondary root object] `file` | `file` | `groups++` |
| [optionally recursive logical root object] `group` | `group` | `units++`|
| `notes` | `notes` | `notes++` |
| [smallest independent fragment root object] `unit` | `unit` | `subunits` |
| `sub-unit` | `segment\|ignorable` | `{ "type": "segment\|ignorable",` |
| `sub-unit @segment="yes"` | `segment` |  `{ "type": "segment",` |
| `sub-unit @segment="no"` | `ignorable` |  `{ "type": "ignorable",` |
| `source` | `source` | `source` |
| `target` | `target` | `target` |
| [character data] | [PCDATA] | `text : [text]` |
 


