<a name="malaya_word2vec" href="#malaya_word2vec">#</a> malaya.<b>malaya_word2vec</b>(<i>size=256</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/word2vec.py "Source")

Loads a [pre-trained word2vec embedded](https://github.com/DevconX/Malaya/tree/master/word2vec) and returns [embedded](#embedded) dictionary.

Supported embedding size
```python
[32,64,128,256,512]
```

<a name="embedded" href="#embedded">#</a> word2vec.<b>embedded</b>

This dictionary contains
```text
nce_weights, freeze word2vec weights.
dictionary, mapped {number : word representation}
```

<a name="Word2Vec" href="#Word2Vec">#</a> malaya.<b>Word2Vec</b>(<i>embed_matrix</i>, <i>dictionary</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/word2vec.py "Source")

An implementation class for Word2Vec model. Has 5 methods supported.

To get a vector representation based on a string given
```python
def get_vector_by_name(word)

'''
word, a string.
this method will return a numpy array.
'''
```

To find nearest words based on semantic meaning
```python
def n_closest(word, num_closest=5, metric='cosine', return_similarity=True)

'''
word, a string.
num_closest, an integer, will return close-N words.
metric, supported {'cityblock', 'cosine', 'euclidean', 'l1', 'l2', 'manhattan'}
return_similarity, a boolean. If True, this method will return list of [word, probability of similarity]
else, this method will return list of words
'''
```

Calculate ```va - vb + vc``` vector for words similarity
```python
def analogy(a, b, c, num=1, metric='cosine')

'''
a, a string.
b, a string.
c, a string.
num, an integer, will return close-N words.
metric, supported {'cityblock', 'cosine', 'euclidean', 'l1', 'l2', 'manhattan'}
this method will return list of words.
'''
```

Get 2D representation of the word vectors using TSNE
```python
def project_2d(start, end)

'''
start, an integer, a start row index for the vector.
end, an integer, an end row index for the vector.
this method will return a numpy array size of [X,2]
'''
```

Vector calculator, Implemented calculator parser for word2vec,
```python
def calculator(equation, num_closest=5, metric='cosine', return_similarity=True)

'''
equation, a string. Eg, 'mahathir + najib'
num_closest, an integer, will return close-N words.
metric, supported {'cityblock', 'cosine', 'euclidean', 'l1', 'l2', 'manhattan'}
return_similarity, a boolean. If True, this method will return list of [word, probability of similarity]
else, this method will return list of words
'''
```