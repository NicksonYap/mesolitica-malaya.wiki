#### 1. Entities Recognition

* Multinomial
* Extreme gradient boosting
* Char Bidirectional
* Word Sequence CRF Bidirectional
* Concat Word and Char CRF Bidirectional

#### 2. Language Detection

* Multinomial
* Extreme gradient boosting

#### 3. Normalizer

* Basic rules
* Fuzzy Normalizer
* Spell Normalizer
* Seq-to-Seq LSTM Beam Decoder Deep learning model

#### 4. Num2Word

* number to text cardinal
* number to text ordinal
* number to currency
* number to year

#### 5. POS-Entities Recognition

* RNN LSTM Deep learning, characters embedding wise only
* RNN LSTM Deep learning, concatenate characters and texts embedding wise
* RNN LSTM Deep learning, concatenate characters and texts embedding wise with Attention layers

#### 6. POS Recognition

* Regex based
* Multinomial
* Extreme gradient boosting
* Char Bidirectional
* Word Sequence CRF Bidirectional
* Concat Word and Char CRF Bidirectional

#### 7. Sentiment Analysis

* RNN LSTM Deep learning model with Bahdanau attention
* RNN LSTM Deep learning model with Luong attention
* RNN LSTM Deep learning model with Hierarchy attention
* RNN LSTM Deep learning model (Bidirectional)
* Stack LSTM + GRU + Conv Deep learning model
* Fast-text Deep learning model
* Pre-trained Multinomial model
* Pre-trained Extreme Gradient model
* Self-train Multinomial model

#### 8. Spell Correction

#### 9. Stemmer

* Regex based
* [Sastrawi](https://github.com/har07/PySastrawi)
* Seq-to-Seq LSTM Beam Decoder Deep learning model

#### 10. Summarization

* Latent Semantic Analysis decomposition based
* Non-negative Matrix Feature decomposition based
* Latent Dirichlet Allocation decomposition based
* Skip-thought vector based

#### 11. Topic Modelling

* Latent Semantic Analysis decomposition based
* Non-negative Matrix Feature decomposition based
* Latent Dirichlet Allocation decomposition based

#### 12. Topics and Influencers analysis

* Leveshtein rules-based
* TF-IDF string matching
* skip-thought vector string matching

#### 13. Toxicity Analysis

* Multinomial models
* Logistic regression models
* Stack LSTM + GRU + Conv Deep learning model

#### 14. Word2Vec

* Pre-trained with size 32, 64, 128, 256, 512 embedding size on local bahasa news