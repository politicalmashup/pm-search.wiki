## Dilipad corpora

We have NL, UK and CA data that we want to include in the XML search system and in   ElasticSearch.

Here we indicate the progress with this.

### NL
* We make a "copy" of the data in the XML system to the elasticsearch system. 
* We will follow the same copying process for the other corpora

### UK
* Jonathan has added timestamps to proc data: are in `mashup3:/scratch/data/dilipad/UKproceedingsWithTimestamps`
* status person and party files unclear.  MM asked Kaspara nd Jonahthan : (2015-02-05)
* 4 Jun 2015: still no UK party files available
```
 Please answer the following questions: I like to know how good the data is before we proceed to incorporate it.
 1) Where are the "pm authority" person and party files you mentioned in the mail below?
 2) And did anyone check whether the mp-refs and party-refs in the proceedings indeed correspond correctly to the ones in the person and party files?
	* Please share the outcome of this check with me. Ideally I like to see counts of speeches with a resolvable speaker and party and counts of speeches without. If there are many with missing references, I like to see a temporal breakdown. 
```

### CA 
* XML (time period 1994-2014) available, parsed from SQL DB: https://openparliament.ca/data-download/
* Quality(attributes, correctness) not as good as NL & UK. 
* Party and member files available. 