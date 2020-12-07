## Philosophy
A wordset is intended to be used as an "IN <set>" VQL query.
For instance :
```sql
SELECT chr FROM variants WHERE gene IN SET["myset"]
```
This is a relevant feature inspired by 'Set' from [SnpSift](https://pcingola.github.io/SnpEff/ss_filter/)


## Creation
A wordSet can be created by clicking the '+' button below the 'WordSets' plugin.<br>
Then click 'Add' and edit the field. Each element of your set **must be on a single line**
For example:
```
KRAS
BRAF
TP53
```
And *not*: `KRAS,BRAF,TP53` ; Or even: `KRAS BRAF TP53` <br>
Then click `Save` and you will be asked to name your wordSet (*eg.*: `myWordSet_name`)

## Querying your wordSet
The VQL query to look into your newly created wordSet is the following:
```sql
SELECT chr FROM variants WHERE gene IN WORDSET["myWordSet_name"]
```