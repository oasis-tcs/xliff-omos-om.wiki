# Localization Interchange Object Model

## LIOM - XLIFF - JLIFF mapping

1. [primary root object] `LIFF` - `xliff` - `files++`
2. [secondary root object] `file` - `file` - `groups++`
3. [optionally recursive logical root object] `group` - `group` - `units++`
4. `notes` - `notes` - `notes++`
5. [smallest independent fragment root object] `unit` - `unit` - `subunits`
6. `sub-unit` - `segment|ignorable` - `{
                    "type": "segment|ignorable",`
7. `sub-unit @segment="yes"` - `segment` -  `{
                    "type": "segment",`
8. `sub-unit @segment="no"` - `ignorable` -  `{
                    "type": "ignorable",`
9. `source` - `source` - `source`
10. `target` - `target` - `target`
11. [character data] - [PCDATA] - `text` : [text]` 
 


