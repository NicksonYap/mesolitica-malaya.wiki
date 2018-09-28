## Models supported

* Latent Semantic Analysis decomposition based
* Non-negative Matrix Feature decomposition based
* Latent Dirichlet Allocation decomposition based

<a name="lda_topic_modelling" href="#lda_topic_modelling">#</a> malaya.<b>lda_topic_modelling</b>(<i>corpus</i>,<i>n_topics=10</i>, <i>max_df=0.95</i>, <i>min_df=2</i>, <i>stemming=True</i>, <i>cleaning=simple_textcleaning</i>, <i>stop_words=STOPWORDS</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/topic_modelling.py "Source")

This function will use Latent Dirichlet decomposition to build topic modelling. This function will returns [TOPIC](#TOPIC) object.

```text
corpus, list of strings.
n_topics, an integer, number of topics want to be modelled.
max_df, a float, between 0 and 1. Default is 0.95, that is means, only words that been used not more than 95% of corpus size.
min_df, an integer. Default is 2, that is means, a word will be selected if at-least contains more than or equal 2 documents
stemming, a boolean. Default is True. Stem words using malaya.sastrawi_stemmer()
cleaning, a text cleaning function. default is text_functions.simple_textcleaning.
stop_words, list of stop words. default is text_functions.STOPWORDS.
```

<a name="nmf_topic_modelling" href="#nmf_topic_modelling">#</a> malaya.<b>nmf_topic_modelling</b>(<i>corpus</i>,<i>n_topics=10</i>, <i>max_df=0.95</i>, <i>min_df=2</i>, <i>stemming=True</i>, <i>cleaning=simple_textcleaning</i>, <i>stop_words=STOPWORDS</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/topic_modelling.py "Source")

This function will use Non-Negative Matrix Features to build topic modelling. This function will returns [TOPIC](#TOPIC) object.

```text
corpus, list of strings.
n_topics, an integer, number of topics want to be modelled.
max_df, a float, between 0 and 1. Default is 0.95, that is means, only words that been used not more than 95% of corpus size.
min_df, an integer. Default is 2, that is means, a word will be selected if at-least contains more than or equal 2 documents
stemming, a boolean. Default is True. Stem words using malaya.sastrawi_stemmer()
cleaning, a text cleaning function. default is text_functions.simple_textcleaning.
stop_words, list of stop words. default is text_functions.STOPWORDS.
```

<a name="lsa_topic_modelling" href="#lsa_topic_modelling">#</a> malaya.<b>lsa_topic_modelling</b>(<i>corpus</i>,<i>n_topics=10</i>, <i>max_df=0.95</i>, <i>min_df=2</i>, <i>stemming=True</i>, <i>cleaning=simple_textcleaning</i>, <i>stop_words=STOPWORDS</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/topic_modelling.py "Source")

This function will use Latent Semantic Analysis to build topic modelling. This function will returns [TOPIC](#TOPIC) object.

```text
corpus, list of strings.
n_topics, an integer, number of topics want to be modelled.
max_df, a float, between 0 and 1. Default is 0.95, that is means, only words that been used not more than 95% of corpus size.
min_df, an integer. Default is 2, that is means, a word will be selected if at-least contains more than or equal 2 documents
stemming, a boolean. Default is True. Stem words using malaya.sastrawi_stemmer()
cleaning, a text cleaning function. default is text_functions.simple_textcleaning.
stop_words, list of stop words. default is text_functions.STOPWORDS.
```

<a name="TOPIC" href="#TOPIC">#</a> malaya.<b>TOPIC</b>(<i>features</i>, <i>comp</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/topic_modelling.py "Source")

An implementation class for Topic Modelling. Has 3 method supported.

To model topics
```python
def get_topics(len_topic)

'''
len_topics, an integer. length of each topics. if 10, each topics supposedly have 10 words.
'''
```

To print topics
```python
def print_topics(len_topic)

'''
len_topics, an integer, length of modelled topics you want to print.
'''
```

To print related top-k sentences
```python
def get_sentences(len_sentence, k=0)

'''
len_sentences, an integer, length of list sentences you want to print based on topics.
k, an integer, chosen topics from print_topics()