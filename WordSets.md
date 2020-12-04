A wordset is intended to be used as an "IN <set>" VQL query.
For instance :

```sql
SELECT chr FROM variants WHERE gene IN SET["myset"]
```
This is a relevant feature inspired by 'Set' from [SnpSift](https://pcingola.github.io/SnpEff/ss_filter/)