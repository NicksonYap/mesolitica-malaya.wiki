## Models supported

* RNN LSTM Deep learning model with Bahdanau attention
* RNN LSTM Deep learning model with Luong attention
* RNN LSTM Deep learning model with Hierarchy attention
* RNN LSTM Bidirectional Deep learning model
* Stack LSTM + GRU + Conv Deep learning model
* Fast-text Deep learning model
* Pre-trained Multinomial model
* Pre-trained Extreme Gradient model
* Self-train Multinomial model

<a name="pretrained_bayes_sentiment" href="#pretrained_bayes_sentiment">#</a> malaya.<b>pretrained_bayes_sentiment</b>() [<>](https://github.com/DevconX/Malaya/blob/master/malaya/sentiment.py "Source")

Loads a [pre-trained multinomial model](https://github.com/DevconX/Malaya/blob/master/sentiment/train-bayes-sentiment.ipynb) and returns [USER_BAYES](#user_bayes) object.

<a name="pretrained_xgb_sentiment" href="#pretrained_xgb_sentiment">#</a> malaya.<b>pretrained_xgb_sentiment</b>() [<>](https://github.com/DevconX/Malaya/blob/master/malaya/sentiment.py "Source")

Loads a [pre-trained XGB model](https://github.com/DevconX/Malaya/blob/master/sentiment/train-xgb-sentiment.ipynb) and returns [USER_XGB](#user_xgb) object.

<a name="deep_sentiment" href="#deep_sentiment">#</a> malaya.<b>deep_sentiment</b>(<i>model='bahdanau'</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/sentiment.py "Source")

Loads a [pre-trained Deep Learning model](https://github.com/DevconX/Malaya/blob/master/sentiment/) and returns [deep_sentiment](#deep_sentiment_object) object.

Supported model,
```python
['bahdanau', 'hierarchical', 'luong', 'bidirectional', 'fast-text', 'stack']
```

<a name="bayes_sentiment" href="#bayes_sentiment">#</a> malaya.<b>bayes_sentiment</b>(<i>corpus</i>,<i>cleaning=True</i>, <i>stemming=True</i>, <i>vector='tfidf'</i>, <i>split_size=0.2</i>, <i>**kwargs</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/sentiment.py "Source")

Train your own labelled corpus on scikit-learn multinomial model.

```text
corpus, list of (text,label), or string directory of,

location
    - kerajaan
      - text.txt
    - pembangkang
      - text.txt

cleaning, a boolean. if True, your corpus will be clean using text_functions.deep_sentiment_textcleaning
stemming, a boolean. if True, your corpus will be stem using stemmer.naive_stemmer
vector, a string, only supported ['tfidf','bow'], if vector == 'tfidf', 
the vectorization technique will use TfidfVectorizer, 
else the vectorization technique will use CountVectorizer
split_size, float between [0,1.0], split size for training and testing batch. if split_size == 0.2,
80% of the corpus will be use to train, 20% will be use for testing, if None,
no splitting will done.
```

this function will returns [USER_BAYES](#user_bayes) object.

<a name="user_bayes" href="#user_bayes">#</a> malaya.<b>USER_BAYES</b>(<i>multinomial</i>, <i>labels</i>, <i>vectorization</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/language_detection.py "Source")

An implementation class for scikit-learn multinomial model. Has 2 methods supported.

To predict a single string
```python
def predict(string, get_proba = False)

'''
string, a string.
get_proba, a boolean.
if get_proba is True, the method will return {result:probability} (dictionary).
else the method will return result (string).
'''
```

To predict a batch of strings
```python
def predict_batch(list_of_strings, get_proba = False)

'''
list_of_string should be 1 dimensional array of strings, supported list, tuple, numpy array.
get_proba, a boolean.
if get_proba is True, the method will return list of {result:probability} (dictionary).
else the method will return list of result (string).
'''
```

<a name="user_xgb" href="#user_xgb">#</a> malaya.<b>USER_XGB</b>(<i>multinomial</i>, <i>labels</i>, <i>vectorization</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/language_detection.py "Source")

An implementation class for xgboost model. Has 2 methods supported.

To predict a single string
```python
def predict(string, get_proba = False)

'''
string, a string.
get_proba, a boolean.
if get_proba is True, the method will return {result:probability} (dictionary).
else the method will return result (string).
'''
```

To predict a batch of strings
```python
def predict_batch(list_of_strings, get_proba = False)

'''
list_of_string should be 1 dimensional array of strings, supported list, tuple, numpy array.
get_proba, a boolean.
if get_proba is True, the method will return list of {result:probability} (dictionary).
else the method will return list of result (string).
'''
```

<a name="deep_sentiment_object" href="#deep_sentiment_object">#</a> malaya.<b>deep_sentiment_object</b>(<i>model</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/sentiment.py "Source")

An implementation class for frozen sentiment models using Tensorflow framework.

To predict a single string
```python
def predict(string)

'''
string, a string.
if self.model in ['luong', 'bahdanau', 'attention'], 
the result will return {'negative':float, 'positive',float, 'attention':list of [word,impact_probability]}
example, {'negative': 0.42894447, 'positive': 0.57105553, 
'attention': [['kerajaan', 0.07550501], ['bencikan', 0.29057813], ['rakyatnya', 0.1474754], ['minyak', 0.48644146]]}
else the result will return {'negative':float, 'positive',float}
'''
```

To predict a batch of strings
```python
def predict_batch(list_of_strings)

'''
list_of_string should be 1 dimensional array of strings, supported list, tuple, numpy array.
if self.model in ['luong', 'bahdanau', 'attention'], 
the result will return list of {'negative':float, 'positive',float, 'attention':list of [word,impact_probability]}
else the result will return list of {'negative':float, 'positive',float}
'''
```