Series of SQL scripts to work with MySQL database _wcorpus_.

You can play with small version of this [database with texts of 3 writers](https://figshare.com/articles/WCorpus_mysql_database_with_texts_of_3_writers/5938150/1).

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

# Machine-readable database schema #

The structure (tables and relations) of the WCorpus database (database layout):

![WCorpus database](https://raw.githubusercontent.com/componavt/wcorpus/master/doc/workbench/db_scheme.png)


# References
* Krizhanovsky A., Kirillov A., Krizhanovskaya N. (2018): WCorpus mysql database with texts of 3 writers. Figshare. https://doi.org/10.6084/m9.figshare.5938150.v1 