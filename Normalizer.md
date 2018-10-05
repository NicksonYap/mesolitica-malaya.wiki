## Models supported

* Basic rules
* Fuzzy Normalizer
* Spell Normalizer
* Seq-to-Seq LSTM Beam Decoder Deep learning model

<a name="load_malay_dictionary" href="#load_malay_dictionary">#</a> malaya.<b>load_malay_dictionary</b>() [<>](https://github.com/DevconX/Malaya/blob/master/malaya/normalizer.py "Source")

This function will return list of malay texts.

<a name="basic_normalizer" href="#basic_normalizer">#</a> malaya.<b>basic_normalizer</b>(<i>string</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/normalizer.py "Source")

```text
string, a string.
this function will return a string.
```

<a name="fuzzy_normalizer" href="#fuzzy_normalizer">#</a> malaya.<b>fuzzy_normalizer</b>(<i>corpus</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/normalizer.py "Source")

```text
corpus, list of strings.
```

This function will returns [FUZZY_NORMALIZE](#FUZZY_NORMALIZE) object.

Usually this function fed with output from [malaya.load_malay_dictionary()](#load_malay_dictionary)

<a name="spell_normalizer" href="#spell_normalizer">#</a> malaya.<b>spell_normalizer</b>(<i>corpus</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/normalizer.py "Source")

```text
corpus, list of strings.
```

This function will returns [SPELL_NORMALIZE](#SPELL_NORMALIZE) object.

Usually this function fed with output from [malaya.load_malay_dictionary()](#load_malay_dictionary)

<a name="deep_normalizer" href="#deep_normalizer">#</a> malaya.<b>deep_normalizer</b>() [<>](https://github.com/DevconX/Malaya/blob/master/malaya/normalizer.py "Source")

Loads a [pre-trained deep learning normalizer model](https://github.com/DevconX/Malaya/tree/master/session/normalizer) and returns [DEEP_NORMALIZER](#DEEP_NORMALIZER) object.

<a name="DEEP_NORMALIZER" href="#DEEP_NORMALIZER">#</a> malaya.<b>DEEP_NORMALIZER</b>(<i>x</i>, <i>logits</i>, <i>sess</i>, <i>dicts</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/normalizer.py "Source")

An implementation class for normalizer deep learning model. Has 1 method supported.

To normalize a string
```python
def normalize(string)

'''
string, a string.
'''
```

<a name="FUZZY_NORMALIZE" href="#FUZZY_NORMALIZE">#</a> malaya.<b>FUZZY_NORMALIZE</b>(<i>normalized</i>, <i>corpus</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/normalizer.py "Source")

An implementation class for adaptive fuzzy rules on self-corpus normalizer. Has 1 method supported.

To normalize a single string
```python
def normalize(string)

'''
string, a string.
this method will return result (string).
'''
```

<a name="SPELL_NORMALIZE" href="#SPELL_NORMALIZE">#</a> malaya.<b>SPELL_NORMALIZE</b>(<i>corpus</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/normalizer.py "Source")

An implementation class for adaptive spelling rules on self-corpus normalizer. Has 1 method supported.

To normalize a single string
```python
def normalize(string,debug=True)

'''
string, a string.
debug, a boolean. If true, will print possible word candidates and Levenshtein distances.
this method will return result (string).
'''
```