## Models supported

* Basic rules
* Adaptive rules with corpus

<a name="basic_normalizer" href="#basic_normalizer">#</a> malaya.<b>basic_normalizer</b>(<i>string</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/normalizer.py "Source")

```text
string, a string.
this function will a string.
```

<a name="naive_normalizer" href="#naive_normalizer">#</a> malaya.<b>naive_normalizer</b>(<i>corpus</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/normalizer.py "Source")

```text
corpus, list of strings.
```

This function will returns [NAIVE_NORMALIZE](#naive_normalize) object.

<a name="naive_normalize" href="#naive_normalize">#</a> malaya.<b>NAIVE_NORMALIZE</b>(<i>user</i>, <i>corpus</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/normalizer.py "Source")

An implementation class for adaptive rules on self-corpus normalizer. Has 1 method supported.

To normalize a single string
```python
def normalize(string)

'''
string, a string.
this method will return result (string).
'''
```