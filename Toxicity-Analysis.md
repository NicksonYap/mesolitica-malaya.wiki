## Models supported

* Multinomial model
* Logistic regression model
* Stack LSTM + GRU + Conv Deep learning model

<a name="multinomial_detect_toxic" href="#multinomial_detect_toxic">#</a> malaya.<b>multinomial_detect_toxic</b>() [<>](https://github.com/DevconX/Malaya/blob/master/malaya/toxic.py "Source")

Loads a [pre-trained multinomial model](https://github.com/DevconX/Malaya/tree/master/session/toxic) and returns [TOXIC](#TOXIC) object.

<a name="logistics_detect_toxic" href="#logistics_detect_toxic">#</a> malaya.<b>logistics_detect_toxic</b>() [<>](https://github.com/DevconX/Malaya/blob/master/malaya/toxic.py "Source")

Loads a [pre-trained logistic model](https://github.com/DevconX/Malaya/tree/master/session/toxic) and returns [TOXIC](#TOXIC) object.

<a name="deep_toxic" href="#deep_toxic">#</a> malaya.<b>deep_toxic</b>() [<>](https://github.com/DevconX/Malaya/blob/master/malaya/toxic.py "Source")

Loads a [pre-trained deep learning model](https://github.com/DevconX/Malaya/tree/master/session/toxic) and returns [CLASSIFIER](#CLASSIFIER) object.

<a name="TOXIC" href="#TOXIC">#</a> malaya.<b>TOXIC</b>(<i>models</i>, <i>vectors</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/toxic.py "Source")

An implementation class for toxic model. Has 2 methods supported.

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

<a name="CLASSIFIER" href="#CLASSIFIER">#</a> malaya.<b>CLASSIFIER</b>(<i>model</i>, <i>dictionary</i>, <i>label</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/keras_model.py "Source")

An implementation class for frozen classifier models using Keras framework.

To predict a single string
```python
def predict(string)

'''
string, a string.
'''
```

To predict a batch of strings
```python
def predict_batch(list_of_strings)

'''
list_of_string should be 1 dimensional array of strings, supported list, tuple, numpy array.
'''
```