## Models supported

* Leveshtein rules-based
* TF-IDF String matching
* SKip-thought vectors String matching

Right now for topics and influencers analysis for _**politics domain**_, Malaya is using Rules-based based on corpus inside [malaya/rules-based/](https://github.com/DevconX/Malaya/tree/master/malaya/rules-based).

We will keep improving [malaya/rules-based/](https://github.com/DevconX/Malaya/tree/master/malaya/rules-based), hopefully.

<a name="fuzzy_get_topics" href="#fuzzy_get_topics">#</a> malaya.<b>fuzzy_get_topics</b>(<i>string</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/topics_influencers.py "Source")

```text
string, a string.
this function will returns list of topics.
```

<a name="fuzzy_get_influencers" href="#fuzzy_get_influencers">#</a> malaya.<b>fuzzy_get_influencers</b>(<i>string</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/topics_influencers.py "Source")

```text
string, a string.
this function will returns list of influencers.
```

<a name="fuzzy_get_location" href="#fuzzy_get_location">#</a> malaya.<b>fuzzy_get_location</b>(<i>string</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/topics_influencers.py "Source")

```text
string, a string.
this function will returns a dictionary {'negeri': [], 'parlimen': [], 'dun': []}.
```

<a name="fast_get_topics" href="#fast_get_topics">#</a> malaya.<b>fast_get_topics</b>(<i>vectorizer='tfidf'</i>, <i>ngrams=(3, 10)</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/topics_influencers.py "Source")

Returns [FAST_SIMILARITY](#FAST_SIMILARITY) object.

```text
vectorizer, string, only supports ['tfidf', 'char'].
ngrams, tuple, ngram for bag-of-chars.
```

<a name="fast_get_influencers" href="#fast_get_influencers">#</a> malaya.<b>fast_get_influencers</b>(<i>vectorizer='tfidf'</i>, <i>ngrams=(3, 10)</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/topics_influencers.py "Source")

Returns [FAST_SIMILARITY](#FAST_SIMILARITY) object.

```text
vectorizer, string, only supports ['tfidf', 'char'].
ngrams, tuple, ngram for bag-of-chars.
```

<a name="deep_get_topics" href="#deep_get_topics">#</a> malaya.<b>deep_get_topics</b>(<i>epoch=5</i>, <i>batch_size=16</i>, <i>embedding_size=256</i>, <i>output_size=300</i>, <i>maxlen=100</i>, <i>ngrams=(1,4)</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/topics_influencers.py "Source")

Returns [DEEP_SIMILARITY](#DEEP_SIMILARITY) object.

```text
epoch, integer, training iteration.
batch_size, integer, minibatch size during training session.
embedding_size, integer, embedding size of a word.
output_size, integer, embedding size of output representing the string.
maxlen, integer, max length of a string.
ngrams, tuple, ngram for bag-of-chars.
```

<a name="deep_get_influencers" href="#deep_get_influencers">#</a> malaya.<b>deep_get_influencers</b>(<i>epoch=10</i>, <i>batch_size=16</i>, <i>embedding_size=256</i>, <i>output_size=300</i>, <i>maxlen=100</i>, <i>ngrams=(1,4)</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/topics_influencers.py "Source")

Returns [DEEP_SIMILARITY](#DEEP_SIMILARITY) object.

```text
epoch, integer, training iteration.
batch_size, integer, minibatch size during training session.
embedding_size, integer, embedding size of a word.
output_size, integer, embedding size of output representing the string.
maxlen, integer, max length of a string.
ngrams, tuple, ngram for bag-of-chars.
```

<a name="FAST_SIMILARITY" href="#FAST_SIMILARITY">#</a> malaya.<b>FAST_SIMILARITY</b>(<i>vectorizer</i>, <i>vectorized</i>, <i>keys</i>, <i>is_influencers=False</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/topics_influencers.py "Source")

An implementation class for scikit-learn TF-IDF model. Has 1 method supported.

To get topics / influencers,
```python
get_similarity(string, anchor = 0.1)

'''
string, a string.
anchor, float between 0-1, threshold for similarity.
'''
```

<a name="DEEP_SIMILARITY" href="#DEEP_SIMILARITY">#</a> malaya.<b>DEEP_SIMILARITY</b>(<i>sess</i>, <i>model</i>, <i>vectorized</i>, <i>keys</i>, <i>dictionary</i>, <i>maxlen</i>, <i>is_influencers=False</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/topics_influencers.py "Source")

An implementation class for skip-thought Tensorflow model. Has 1 method supported.

To get topics / influencers,
```python
get_similarity(string, anchor = 0.5)

'''
string, a string.
anchor, float between 0-1, threshold for similarity.
'''
```