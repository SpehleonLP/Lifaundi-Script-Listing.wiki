### Global Functions
**[future](future "")<T><[GenomeSlot](GenomeSlot "")@>@ Load([Genome::Type](GenomeSlot#Genome__Type ""), const [string](string ""), float chance)**



**[future](future "")<T><[GenomeSlot](GenomeSlot "")@>@ Load([Genome::Type](GenomeSlot#Genome__Type ""), const [string](string ""), const [string](string ""), float chance)**



**void RegisterBuilder([string](string "") genus, [Genome::GenomeBuilder](Genome__GenomeBuilder "")@)**



**[future](future "")<T><[GameObject](GameObject "")@>@ Deifact([GenomeSlot](GenomeSlot "")@)**



### Methods

**void takeFrom([GenomeSlot](GenomeSlot "")@)**



**bool empty() const**



**[future](future "")<T><[array](array "")<T><float>@>@ initialConcentrations() const**



### Operators

**void opCmp([GenomeSlot](GenomeSlot "")) const**



**void = [GameObject](GameObject "")@ *<<* [GenomeSlot](GenomeSlot "")**

e.g. 'object << genome'; loads genome into the object, (assuming object has no genome set).  Blocking.

### Properties

**[string](string "") moniker**

The minimum (x) and maximum (y) intensity of the light during flashing.

# Type
| Name | Value | Description |
| --- | --- | --- |
| Creature | 0 |  |
| Texture | 1 |  |
| Plant | 2 |  |
| Critter | 3 |  |

