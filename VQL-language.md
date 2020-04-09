
### Fields 
string or function 

```
chr,
pos,
genotype("boby").GT 
genotype("boby").isHetero
genotype("boby").isHomo
phenotype("boby")
genotype(*).isHomo  # All samples 


```

### Operateur 

```
field == 3 
field >= 3 
field in ('CFTR','GJB2')
field has exonic   #   field = exonic;utr;truc 
field == None
field is None
field LIKE "%boby%"    # LIKE 
field ~ "exon.+"       # REGEXP 

genotype(all).DP > 10  ==>  genotype("boby").DP > 10 and genotype("sacha").DP > 10 and genotype("sacha").DP > 10 
genotype(any).DP > 10  ==>  genotype("boby").DP > 10 or genotype("sacha").DP > 10 or genotype("sacha").DP > 10 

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
SELECT chr,pos, gene, sample("boby").GT FROM variants WHERE gene in set("hpo")
SELECT chr,pos, gene, sample("boby").GT FROM variants WHERE gene in set("hpo")
SELECT chr,pos, gene, sample("boby").GT FROM variants WHERE case_count = 3 and normal_count = 0

```

### Create Statement 
```
CREATE boby FROM variants WHERE gene in ("CFTR","TRUC")
CREATE boby FROM variants IN BED("exome.bed")
CREATE truc = variant - boby
```




