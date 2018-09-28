## Models supported

* Regex based
* Sastrawi
* Seq-to-Seq LSTM Beam Decoder Deep learning model

<a name="naive_stemmer" href="#naive_stemmer">#</a> malaya.<b>naive_stemmer</b>(<i>word</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/stemmer.py "Source")

Stemming a word using Regex.

```text
word, a string.
```

<a name="sastrawi_stemmer" href="#sastrawi_stemmer">#</a> malaya.<b>sastrawi_stemmer</b>(<i>sentence</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/stemmer.py "Source")

Stemming a sentence using Regex.

```text
sentence, a string.
```

<a name="deep_stemmer" href="#deep_stemmer">#</a> malaya.<b>deep_stemmer</b>() [<>](https://github.com/DevconX/Malaya/blob/master/malaya/stemmer.py "Source")

Loads a [pre-trained deep learning stemmer model](https://github.com/DevconX/Malaya/tree/master/session/stemmer) and returns [Deep_Stemmer](#Deep_Stemmer) object.

<a name="Deep_Stemmer" href="#Deep_Stemmer">#</a> malaya.<b>Deep_Stemmer</b>(<i>x</i>, <i>logits</i>, <i>sess</i>, <i>dicts</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/stemmer.py "Source")

An implementation class for stemmer deep learning model. Has 1 method supported.

To stem a string
```python
def stem(string)

'''
string, a string.
'''
```