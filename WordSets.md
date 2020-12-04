A wordset is intended to be used as an "IN <set>" VQL query.
For instance :

```sql
SELECT chr FROM variants WHERE gene IN SET["myset"]
```
This is a relevant feature inspired by 'Set' from [SnpSift](https://pcingola.github.io/SnpEff/ss_filter/)


A wordSet can be created by clicking the '+' button below the 'WordSets' plugin
Then click 'Add' and edit the field. Each element of your set **must be on a single line**
For example:
```
KRAS
BRAF
TP53
```

And not:
```
KRAS,BRAF,TP53
```
Or:
```
KRAS BRAF TP53
```