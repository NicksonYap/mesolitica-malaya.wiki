## Models supported

* Multinomial
* Extreme gradient boosting
* Char Bidirectional
* Word Sequence CRF Bidirectional
* Concat Word and Char CRF Bidirectional

**_I strongly suggest to use Entities Recognition and POS Recognition. This model pretty much deprecated._**

<a name="describe_entities" href="#describe_entities">#</a> malaya.<b>describe_entities</b>() [<>](https://github.com/DevconX/Malaya/blob/master/malaya/__init__.py "Source")

Will describe entities supported.
```text
OTHER - not related, out of scope
law - documents, law related
location - location, place
organization - Organization, company, government, parties
person - person, group of people, believes, special names
quantity - countable
time - date, day, time
```

<a name="multinomial_entities" href="#multinomial_entities">#</a> malaya.<b>multinomial_entities</b>(<i>string</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/entities.py "Source")

```text
string, a string.
this function will returns list of (word,entity)
```

<a name="xgb_entities" href="#xgb_entities">#</a> malaya.<b>xgb_entities</b>(<i>string</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/entities.py "Source")

```text
string, a string.
this function will returns list of (word,entity)
```

<a name="get_available_entities_models" href="#get_available_entities_models">#</a> malaya.<b>get_available_entities_models</b>() [<>](https://github.com/DevconX/Malaya/blob/master/malaya/__init__.py "Source")

Will describe deep learning models supported.
```python
['char', 'word', 'concat']
```

<a name="deep_entities" href="#deep_entities">#</a> malaya.<b>deep_entities</b>(<i>model='concat'</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/entities.py "Source")

Loads a [pre-trained Deep Learning model](https://github.com/DevconX/Malaya/tree/master/session/entities) and returns [DEEP_MODELS](#DEEP_MODELS) object.

<a name="DEEP_MODELS" href="#DEEP_MODELS">#</a> malaya.<b>DEEP_MODELS</b>(<i>model</i>,<i>settings</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/keras_model.py "Source")

An implementation class for frozen entities models using Keras framework.

To predict a single string
```python
def predict(string)

'''
string, a string.
this method will return a list of(word, entity)
'''
```