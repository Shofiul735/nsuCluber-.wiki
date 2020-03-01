**Tool:** Sphinx

**Advantages of Sphinx:** 

1. Ridiculously fast search on large (multi GB) datasets, bordering on magic 
2. Very fast indexing and small index size
3. Great relevance, can be tuned even further with field weighting and proximity limits
4. Support for morphology; soundex & porter stemmers (EN & RU) included
5. Integrates very well with mySQL, also can use XML as a source to support any project
6. Pure PHP API, no recompiling necessary. Also has Perl, Python & Ruby APIs.

**Disadvantages of Sphinx:**

1. No live updates, but you can come close with an index + delta scheme.
2. Supports only positive integers for grouping / filtering.

