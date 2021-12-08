### Overview
Access the biological state of a currently living thing, such as a creature or a plant.
### Global Functions
**bool IsSameSpecies(const [Biology](Biology "")@, const [Biology](Biology "")@)**



**bool IsCompatibleGender(const [Biology](Biology "")@, const [Biology](Biology "")@)**



**[GameObject](GameObject "")@ GetSelected()**



**bool SetSelected(const [GameObject](GameObject "")@ it)**



**bool IsSelected(const [GameObject](GameObject "")@ it)**



**int MATE([Biology](Biology "")@, [Biology](Biology "")@, int litterSize = 1, float probabilityMale = .5)**

Mate two genomes with each other; requires one to be producing sperm and the other to be producing eggs. If successful, the sperm is transmitted to the female and there is a chance of conception. The returned number is the number of eggs fertilized. Retrieve the newly created genome's moniker with getEmbryoMoniker(n), extract it from the mother and prepare for egg laying with TransferEmbryo(n).

### Factories
**[Biology](Biology "")@ GetBiology([GameObject](GameObject "")@)**



### Methods

**int attention() const**



**int decision() const**



**float getChemical(int) const**



**float adjustChemical(int, float)**



**bool isAwake() const**



**void die()**



**float get\_latency(int)**



**bool IsPregnant() const**



**[string](string "") getEmbryo(int n) const**

Get the moniker of the child in the nth genome slot

**[GenomeSlot](GenomeSlot "")@ TransferEmbryo(int = 0)**

Extract the child so it will no longer be held in the creature.

### Properties

**bool zombie**



**bool paused**



**bool asleep**



**bool dreaming**



**bool unconcious**



**bool dead**



**const float latency**



**int age**



**float drive**



# Age
| Name | Value | Description |
| --- | --- | --- |
| Embryo | 0 |  |
| Infant | 1 |  |
| Child | 2 |  |
| Adolescent | 3 |  |
| Youth | 4 |  |
| Adult | 5 |  |
| Old | 6 |  |
| Ancient | 7 |  |

