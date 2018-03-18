Series of SQL scripts to work with MySQL database _wcorpus_.

Number of authors: 2264.
```SQL
use wcorpus;
SELECT COUNT(*) FROM authors;
```

IDs of authors with parsed texts:
```SQL
select distinct author_id from texts,sentences where sentences.text_id=texts.id and included=1;`
```

There are three authors with author_id: 423, 62, 298 (Fyodor Dostoevsky, Leo Tolstoy and Anton Chekhov).

Number of texts written by 3 authors: 2651.
```SQL
select count(*) from texts where author_id in (62, 298, 423);`
```

Number of parsed texts (included into the research): 2635.
```SQL
select count(*) from texts where author_id in (62, 298, 423) and included=1;`
```

Number of parsed sentences: 332860.
```SQL
select count(*) from sentences;`
```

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

Number of manually tagged (marked) sentences: 1519.
```SQL
select count(*) from lemma_sentence_synset;`
```