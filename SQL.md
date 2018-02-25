Series of SQL scripts to work with MySQL database _wcorpus_.

Number of authors:
```SQL
use wcorpus;
SELECT COUNT(*) FROM authors;
```
2264

IDs of authors with parsed texts:
```SQL
select distinct author_id from texts,sentences where sentences.text_id=texts.id and included=1;`
```

There are three authors with author_id: 423, 62, 298

Number of texts written by 3 authors:
```SQL
select count(*) from texts where author_id in (62, 298, 423);`
```
2651

Number of parsed texts (included into research):
```SQL
select count(*) from texts where author_id in (62, 298, 423) and included=1;`
```
2635

Number of parsed sentences:
```SQL
select count(*) from sentences;`
```
332860

```SQL
select count(*) from wordforms;`
```
215262

```SQL
select count(*) from lemmas;`
```
76314

```SQL
select count(*) from synsets;`
```
42

```SQL
select count(*) from sentence_wordform;`
```
4316440

Number of manually tagged (marked) sentences:
```SQL
select count(*) from lemma_sentence_synset;`
```
1519