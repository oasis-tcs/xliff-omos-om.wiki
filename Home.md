# Localization Interchange Object Model

## LIOM - XLIFF - JLIFF mapping

1. `LIFF` - `xliff` - `files++`
2. `file` - `file` - `groups++`
3. `group` - `group` - `units++`
4. `notes` - `notes` - `notes++`
5. `unit` - `unit` - `subunits`
6. `sub-unit` - `segment|ignorable` - `{
                    "type": "segment|ignorable",`
7. `sub-unit @segment="yes"` - `segment` -  `{
                    "type": "segment",`
8. `sub-unit @segment="no"` - `ignorable` -  `{
                    "type": "ignorable",`
9. `source` - `source` - `source`
10. `target` - `target` - `target`
11. `[character data]` - 
 


