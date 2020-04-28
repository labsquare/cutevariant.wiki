### Fields 
```
chr,
pos,
sample("boby").GT 
sample("boby").isHetero
sample("boby").isHomo
sample("boby")
sample(all).isHomo  # All samples  (AND)
sample(any).isHomo  # At least one sample  (OR)
```

### Operateur 

```
field == 3 
field >= 3 
field in ('CFTR','GJB2')
field has exonic   #   field = exonic;utr;truc 
field == None
field is None
field LIKE "%boby%"    # LIKE 
field =~ "exon.+"       # REGEXP 

genotype(all).DP > 10  ==>  genotype("boby").DP > 10 and genotype("sacha").DP > 10 and genotype("sacha").DP > 10 
genotype(any).DP > 10  ==>  genotype("boby").DP > 10 or genotype("sacha").DP > 10 or genotype("sacha").DP > 10 

```

### Values 

```
val = 3,
val = 3.4,
val = "CFTR"
val = None
val = True
val IN (a,b,c)
val IN set("sacha") # Create value table and intersect within 

```


### Select statement 
```
SELECT chr,pos FROM variants 
SELECT chr,pos FROM variants WHERE pos > 30 
SELECT chr,pos, gene FROM variants WHERE gene = 'CFTR'
SELECT chr,pos, gene FROM variants WHERE gene in ('CFTR','GJB2')
SELECT chr,pos, gene, sample("boby").GT FROM variants WHERE gene in ('CFTR','GJB2') AND transcripts = "truc"
SELECT chr,pos, gene, sample("boby").GT FROM variants WHERE sample("boby").GT = 1
SELECT chr,pos, gene, sample("boby").GT FROM variants WHERE sample("boby").isHetero = True
SELECT chr,pos, gene, sample("boby").GT FROM variants WHERE consequence has "exon"
SELECT chr,pos, gene, sample("boby").GT FROM variants WHERE regulation has "iron_transport"
SELECT chr,pos, gene, sample("boby").GT FROM variants WHERE gene in set("hpo.txt")
SELECT chr,pos, gene, sample("boby").GT FROM variants WHERE gene in set("hpo.txt")
SELECT chr,pos, gene, sample("boby").GT FROM variants WHERE case_count = 3 and normal_count = 0
SELECT chr,pos, gene, sample("boby").GT FROM variants WHERE case_count = 3 and normal_count = 0 ORDER BY truc
```

### Create Statement 
```
CREATE boby FROM variants WHERE gene in ("CFTR","TRUC")
CREATE boby FROM variants INTERSECT BED("exome.bed")
CREATE truc = variant - boby   # EXCEPT
CREATE truc = variant & boby # INTERSECT
CREATE truc = variant  + boby # UNION 

CREATE denovo = (maman + papa ) - enfant 
```
### Show Command

```
Show selections 
Show sets 
Show fields 
Show samples 
```

### Import command 

```
Import set "/home/sacha/test.txt"
```

### Drop command 
```
Drop selections boby2 
Drop sets boby5 
```

