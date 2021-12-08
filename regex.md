### Overview
regexes from the [re2 library](https://github.com/google/re2/wiki/Syntax)
### Global Functions
**bool FullMatch([string](string ""), const [regex](regex "")@, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, uint64 begin = 0, uint64 end = 0xFFFFFFFFFFFFFFFF)**



**bool PartialMatch([string](string ""), const [regex](regex "")@, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, uint64 begin = 0, uint64 end = 0xFFFFFFFFFFFFFFFF)**



**int Consume([string](string ""), const [regex](regex "")@, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, uint64 begin = 0, uint64 end = 0xFFFFFFFFFFFFFFFF)**



**int FindAndConsume([string](string ""), const [regex](regex "")@, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, ?&out = null, uint64 begin = 0, uint64 end = 0xFFFFFFFFFFFFFFFF)**



**bool Replace([string](string "")&out outs, [string](string "") text, const [regex](regex "")@, [string](string "") rewrite)**



**int GlobalReplace([string](string "")&out outs, [string](string "") text, const [regex](regex "")@, [string](string "") rewrite)**



**bool Extract([string](string "")&out outs, [string](string "") text, const [regex](regex "")@, [string](string "") rewrite)**



**[string](string "") EscapeString([string](string ""))**



**[array](array "")<T><[string](string "")>@ GetFullMatches([array](array "")<T><[string](string "")>, const [regex](regex "")@)**



**[array](array "")<T><[string](string "")>@ GetPartialMatches([array](array "")<T><[string](string "")>, const [regex](regex "")@)**



**[string](string "") SelectFullMatch([array](array "")<T><[string](string "")>, const [regex](regex "")@)**



**[string](string "") SelectPartialMatch([array](array "")<T><[string](string "")>, const [regex](regex "")@)**



### Factories
**regex([string](string ""))**



### Methods

**[string](string "")&inout get\_pattern()**



**int get\_capturingGroups()**



**int get\_programSize()**



**bool match([string](string ""), uint64 begin = 0, uint64 end = 0xFFFFFFFFFFFFFFFF, [re2::Anchor](regex#re2__Anchor "") match = re2 :: Anchor :: Anywhere, [array](array "")<T><[string](string "")>@ submatch = null)**



**bool checkRewriteString([string](string ""), [string](string "")&out)**



**bool rewrite([string](string "")&out, [string](string ""), [array](array "")<T><[string](string "")>@ vec)**



# Anchor
| Name | Value | Description |
| --- | --- | --- |
| Anywhere | 0 |  |
| FromStart | 1 |  |
| FullLine | 2 |  |

