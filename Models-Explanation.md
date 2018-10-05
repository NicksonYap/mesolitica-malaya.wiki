<a href="#bidirectional_rnn">Bidirectional RNN</a>

<a href="#luong">Luong & Bahdanau Attention</a>

<a href="#hierarchy">Hierarchical Attention</a>

<a href="#crf">CRF Layer</a>

<a href="#seq2seq">Sequence-to-Sequence Model</a>

<a href="#stack_rnn">Stack LSTM + GRU + Conv Deep learning model</a>

## <a name="bidirectional_rnn" href="#bidirectional_rnn">#</a> Bidirectional RNN

![alt text](http://huseinhouse.com/img/bidirectional.svg)

We use Bidirectional RNN for our one of sentiment analysis model, simply can call it by `malaya.deep_sentiment('bidirectional')`.

Good thing about bidirectional, instead just learn `p(saya|bencikan)` probability of `awak | bencikan | sangat | saya`, it also learn `p(bencikan|saya)` probability of `saya| bencikan | sangat | awak`.

## <a name="luong" href="#luong">#</a> Luong & Bahdanau Attention

<p align="left">
    <img src="http://cnyah.com/2017/08/01/attention-variants/attention-mechanisms.png" width="60%" />
</p>

We use Luong & Bahdanau as attention layer for our sentiment analysis model, simply can call it by `malaya.deep_sentiment('luong')` or `malaya.deep_sentiment('bahdanau')`

Bahdanau: Previous hidden states will squashed into attention function, concat with current state, ready for next hidden state. Bahdanau brings attention into hidden states density.

Luong: Previous hidden states will squashed into attention function, concat with current state, ready for next input state. Luong brings attention into input states density.

## <a name="hierarchy" href="#hierarchy">#</a> Hierarchical Attention

<p align="left">
    <img src="https://richliao.github.io/images/FeedForwardAttention.png" width="60%" />
</p>

We use hierarchical attention for our sentiment analysis model, simply can call it by `malaya.deep_sentiment('hierarchical')`.

Basically we just softmax the RNN output density.

## <a name="crf" href="#crf">#</a> CRF Layer

<p align="left">
    <img src="https://www.depends-on-the-definition.com/wp-content/uploads/2017/10/many_to_many-945x489.png" width="60%" />
</p>

We use CRF for our Entities and POS recognition.

## <a name="seq2seq" href="#seq2seq">#</a> Sequence-to-Sequence Model

<p align="left">
    <img src="https://cdn-images-1.medium.com/max/1600/1*Ismhi-muID5ooWf3ZIQFFg.png" width="60%" />
</p>

We use sequence-to-sequence model for our Stemmer model.

Basically it combined 2 recurrent neural network, left one called `encoder`, right one called `decoder`. Encoder had to change our input into `thought vector` that compressed information for `decoder` to learn to predict correct sequences.

## <a name="stack_rnn" href="#stack_rnn">#</a> Stack LSTM + GRU + Conv Deep learning model

![alt text](http://huseinhouse.com/img/stack-model.png)

We use Stack model for our one of sentiment and toxicity analysis models, simply can call it by `malaya.deep_sentiment('stack')`, `malaya.deep_toxic()`.