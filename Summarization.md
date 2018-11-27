## Models supported

* Latent Semantic Analysis decomposition based
* Non-negative Matrix Feature decomposition based
* Latent Dirichlet Allocation decomposition based
* Skip-thought vector based

<a name="summarize_lsa" href="#summarize_lsa">#</a> malaya.<b>summarize_lsa</b>(<i>corpus</i>,<i>maintain_original=False</i>, <i>top_k=3</i>, <i>important_words=3</i>, <i>return_cluster=True</i>, <i>**kwargs</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/summarization.py "Source")

```text
corpus, list of strings to summarize.
maintain_original, boolean. If true, the summary will apply stop words filter.
top_k, integer, total number of sentences will be selected.
important_words, integer, total number of important words will be selected.
return cluster, boolean. If true, important words will be clustered together based on sub-strings.
```

<a name="summarize_lda" href="#summarize_lda">#</a> malaya.<b>summarize_lda</b>(<i>corpus</i>,<i>maintain_original=False</i>, <i>top_k=3</i>, <i>important_words=3</i>, <i>return_cluster=True</i>, <i>**kwargs</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/summarization.py "Source")

```text
corpus, list of strings to summarize.
maintain_original, boolean. If true, the summary will apply stop words filter.
top_k, integer, total number of sentences will be selected.
important_words, integer, total number of important words will be selected.
return cluster, boolean. If true, important words will be clustered together based on sub-strings.
```

<a name="summarize_nmf" href="#summarize_nmf">#</a> malaya.<b>summarize_nmf</b>(<i>corpus</i>,<i>maintain_original=False</i>, <i>top_k=3</i>, <i>important_words=3</i>, <i>return_cluster=True</i>, <i>**kwargs</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/summarization.py "Source")

```text
corpus, list of strings to summarize.
maintain_original, boolean. If true, the summary will apply stop words filter.
top_k, integer, total number of sentences will be selected.
important_words, integer, total number of important words will be selected.
return cluster, boolean. If true, important words will be clustered together based on sub-strings.
```

<a name="summarize_deep_learning" href="#summarize_deep_learning">#</a> malaya.<b>summarize_deep_learning</b>() [<>](https://github.com/DevconX/Malaya/blob/master/malaya/summarization.py "Source")

Loads a pre-trained skip-thought vector model and returns [DEEP_SUMMARIZER](#DEEP_SUMMARIZER) object.

<a name="DEEP_SUMMARIZER" href="#DEEP_SUMMARIZER">#</a> malaya.<b>DEEP_SUMMARIZER</b>(<i>sess</i>, <i>x</i>, <i>logits</i>, <i>w2v</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/skip-thought.py "Source")

An implementation class for frozen skip-thought vector models using Tensorflow framework.

To summarize a corpus
```python
def summarize(corpus, maintain_original = False, top_k = 3)

'''
corpus, list of strings or a string.
maintain_original, boolean, if True, will remove numbers and special characters
top_k, integer, total number of sentences will be selected.
'''
```