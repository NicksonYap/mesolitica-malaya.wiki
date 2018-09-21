## Models supported

* Regex based
* Multinomial
* Extreme gradient boosting
* Char Bidirectional
* Word Sequence CRF Bidirectional
* Concat Word and Char CRF Bidirectional

<a name="naive_pos" href="#naive_pos">#</a> malaya.<b>naive_pos</b>(<i>string</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/pos.py "Source")

```text
string, a string.
this function will returns list of (word,pos)
```

<a name="describe_pos" href="#describe_pos">#</a> malaya.<b>describe_pos</b>() [<>](https://github.com/DevconX/Malaya/blob/master/malaya/__init__.py "Source")

Will describe POS supported.
```text
ADJ - Adjective, kata sifat
ADP - Adposition
ADV - Adverb, kata keterangan
ADX - Auxiliary verb, kata kerja tambahan
CCONJ - Coordinating conjuction, kata hubung
DET - Determiner, kata penentu
NOUN - Noun, kata nama
NUM - Number, nombor
PART - Particle
PRON - Pronoun, kata ganti
PROPN - Proper noun, kata ganti nama khas
SCONJ - Subordinating conjunction
SYM - Symbol
VERB - Verb, kata kerja
X - Other
```

<a name="multinomial_pos" href="#multinomial_pos">#</a> malaya.<b>multinomial_pos</b>(<i>string</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/pos.py "Source")

```text
string, a string.
this function will returns list of (word,POS)
```

<a name="xgb_pos" href="#xgb_pos">#</a> malaya.<b>xgb_pos</b>(<i>string</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/pos.py "Source")

```text
string, a string.
this function will returns list of (word,POS)
```

<a name="get_available_pos_models" href="#get_available_pos_models">#</a> malaya.<b>get_available_entities_models</b>() [<>](https://github.com/DevconX/Malaya/blob/master/malaya/__init__.py "Source")

Will describe deep learning models supported.
```python
['char', 'word', 'concat']
```

<a name="deep_pos" href="#deep_pos">#</a> malaya.<b>deep_pos</b>(<i>model='concat'</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/entities.py "Source")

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