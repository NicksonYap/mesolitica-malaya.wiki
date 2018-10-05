## Models supported

* RNN LSTM Deep learning, characters embedding wise only
* RNN LSTM Deep learning, concatenate characters and texts embedding wise
* RNN LSTM Deep learning, concatenate characters and texts embedding wise with Attention layers

**_I strongly suggest to use Entities Recognition and POS Recognition. This model pretty much deprecated._**

<a name="get_available_pos_entities_models" href="#get_available_pos_entities_models">#</a> malaya.<b>get_available_pos_entities_models</b>() [<>](https://github.com/DevconX/Malaya/blob/master/malaya/pos_entities.py "Source")

Supported model,
```python
['char', 'concat', 'attention']
```

<a name="deep_pos_entities" href="#deep_pos_entities">#</a> malaya.<b>deep_pos_entities</b>(<i>model='attention'</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/pos_entities.py "Source")

Loads a [pre-trained Deep Learning model](https://github.com/DevconX/Malaya/tree/master/session/entities-pos) and returns [DEEP_MODELS](#DEEP_MODELS) object.

Documentations for these state-of-arts will be released soon, hopefully, erm.

<a name="DEEP_MODELS" href="#DEEP_MODELS">#</a> malaya.<b>DEEP_MODELS</b>(<i>nodes</i>,<i>sess</i>,<i>predict</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/pos_entities.py "Source")

An implementation class for frozen sentiment models using Tensorflow framework.

To predict a single string
```python
def predict(string)

'''
string, a string.
this method will return a list of(word, entity, pos)
'''
```

