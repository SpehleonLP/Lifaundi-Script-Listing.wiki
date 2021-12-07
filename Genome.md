### Global Functions
**[Genome](Genome "")@ GetGenome([GameObject](GameObject "")@)**



**bool IsSameSpecies(const [Genome](Genome "")@, const [Genome](Genome "")@)**



**bool IsCompatibleGender(const [Genome](Genome "")@, const [Genome](Genome "")@)**



**[GameObject](GameObject "")@ GetSelected()**



**bool SetSelected(const [GameObject](GameObject "")@ it)**



**bool IsSelected(const [GameObject](GameObject "")@ it)**



**int MATE([Genome](Genome "")@, [Genome](Genome "")@, int = 1, float = .5)**



### Factories
**Genome([GameObject](GameObject "")@)**



### Methods

**int attention() const**



**int decision() const**



**float getChemical(int) const**



**float adjustChemical(int, float)**



**bool isAwake() const**



**void die()**



**bool IsPregnant() const**



**[GenomeSlot](GenomeSlot "")@ TransferEmbryo(int = 0)**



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



**[string](string "") embryo**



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

