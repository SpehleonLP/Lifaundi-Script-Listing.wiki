### Overview
regexes from the [re2 library](https://github.com/google/re2/wiki/Syntax)
### Factories
**regex([string](string ""))**

### Methods
**[string](string "")&inout get\_pattern()**

**int get\_capturingGroups()**

**int get\_programSize()**

**bool match([string](string ""), uint64 begin = 0, uint64 end = 0xFFFFFFFFFFFFFFFF, [re2::Anchor](re2__Anchor "") match = re2 :: Anchor :: Anywhere, [array](array "")<T><[string](string "")>@ submatch = null)**

**bool checkRewriteString([string](string ""), [string](string "")&out)**

**bool rewrite([string](string "")&out, [string](string ""), [array](array "")<T><[string](string "")>@ vec)**

# Anchor
| Name | Value | Description |
| --- | --- | --- |
| Anywhere | 0 |  |
| FromStart | 1 |  |
| FullLine | 2 |  |

# Anchor
| Name | Value | Description |
| --- | --- | --- |
| Anywhere | 0 |  |
| FromStart | 1 |  |
| FullLine | 2 |  |

