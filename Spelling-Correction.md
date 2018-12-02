<a name="naive_speller" href="#naive_speller">#</a> malaya.<b>naive_speller</b>(<i>corpus</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/spell.py "Source")

```text
corpus, list of strings.
```

This function will returns [SPELL](#SPELL) object.

Usually this function fed with output from [malaya.load_malay_dictionary()](https://github.com/DevconX/Malaya/blob/master/malaya/normalizer.py#L230)

<a name="SPELL" href="#SPELL">#</a> malaya.<b>SPELL</b>(<i>corpus</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/spell.py "Source")

An implementation class for spelling correction. Has 1 method supported.

To correct a single string
```python
def correct(string, first_char = True, debug = True)

'''
string, a string.
this method will return result (string).
first_char, boolean, if True, bag-of-words selected only based on first characters.
debug, boolean, if True, will print every score of selected words.
'''
```