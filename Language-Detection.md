## Models supported

* Multinomial
* Extreme gradient boosting

<a name="multinomial_detect_languages" href="#multinomial_detect_languages">#</a> malaya.<b>multinomial_detect_languages</b>() [<>](https://github.com/DevconX/Malaya/blob/master/malaya/language_detection.py "Source")

Loads a [pre-trained multinomial model](https://github.com/DevconX/Malaya/blob/master/language-detection/language-detection.ipynb) and returns [USER_BAYES](#user_bayes) object.

<a name="xgb_detect_languages" href="#xgb_detect_languages">#</a> malaya.<b>xgb_detect_languages</b>() [<>](https://github.com/DevconX/Malaya/blob/master/malaya/language_detection.py "Source")

Loads a [pre-trained XGB model](https://github.com/DevconX/Malaya/blob/master/language-detection/language-detection-xgboost.ipynb) and returns [USER_XGB](#user_xgb) object.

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