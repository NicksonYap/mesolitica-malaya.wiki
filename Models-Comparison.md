<a href="#entities_recognition">Entities Recognition</a>

<a href="#pos_recognition">POS Recognition</a>

<a href="#language_detection">Language Detection</a>

<a href="#pos_entities_recognition">POS-Entities Recognition</a>

<a href="#sentiment_analysis">Sentiment Analysis</a>

<a href="#toxicity_analysis">Toxicity Analysis</a>

<a href="#word2vec">Word2Vec</a>

**_Validation data may not really represented the real world accuracy._**

## <a name="entities_recognition" href="#entities_recognition">#</a> Entities Recognition

Higher is better. The accuracy tested on 20% of the dataset. 80% of it to train, 20% of it to test.

<p align="left">
    <img src="http://huseinhouse.com/img/entities-comparison.png" width="60%" />
</p>

<details><summary>Multinomial</summary>

```text
              precision    recall  f1-score   support

       OTHER       0.95      0.93      0.94      9536
         law       0.56      0.25      0.34        20
    location       0.60      0.67      0.63       397
organization       0.46      0.62      0.53       478
      person       0.66      0.75      0.70       739
    quantity       0.47      0.33      0.39       242
        time       0.69      0.59      0.64       278

 avg / total       0.88      0.87      0.88     11690

```
</details>

<details><summary>XGB</summary>

```text
              precision    recall  f1-score   support

       OTHER       0.93      0.97      0.95      9505
         law       1.00      0.43      0.60        14
    location       0.68      0.61      0.64       389
organization       0.63      0.49      0.55       490
      person       0.83      0.71      0.76       779
    quantity       0.63      0.61      0.62       251
        time       0.84      0.60      0.70       262

 avg / total       0.90      0.90      0.90     11690

```
</details>

<details><summary>Char</summary>

```text

              precision    recall  f1-score   support

       OTHER       0.87      0.98      0.92      4729
organization       0.48      0.13      0.20       237
      person       0.71      0.44      0.54       386
        time       0.76      0.44      0.56       145
    location       0.64      0.18      0.28       200
    quantity       0.63      0.57      0.60       135
         law       0.00      0.00      0.00        13

 avg / total       0.83      0.85      0.83      5845

```
</details>

<details><summary>Word</summary>

```text

              precision    recall  f1-score   support

       OTHER       1.00      1.00      1.00    236927
         law       1.00      0.99      1.00       500
    location       1.00      1.00      1.00     10216
organization       1.00      1.00      1.00     11752
      person       1.00      1.00      1.00     19320
    quantity       1.00      1.00      1.00      7097
        time       1.00      0.99      1.00      6188

 avg / total       1.00      1.00      1.00    292000

```
</details>

<details><summary>Concat</summary>

```text

              precision    recall  f1-score   support

       OTHER       1.00      1.00      1.00    236000
         law       1.00      0.99      1.00       472
    location       1.00      1.00      1.00     10303
organization       1.00      1.00      1.00     12525
      person       1.00      1.00      1.00     19828
    quantity       1.00      1.00      1.00      6599
        time       1.00      1.00      1.00      6273

 avg / total       1.00      1.00      1.00    292000


```
</details>

## <a name="pos_recognition" href="#pos_recognition">#</a> Part-of-Speech Recognition

Higher is better. The accuracy tested on 20% of the dataset. 80% of it to train, 20% of it to test.

<p align="left">
    <img src="http://huseinhouse.com/img/pos-comparison.png" width="60%" />
</p>

<details><summary>Multinomial</summary>

```text
             precision    recall  f1-score   support

        ADJ       0.64      0.58      0.61      4101
        ADP       0.88      0.89      0.88     10755
        ADV       0.68      0.75      0.71      4285
        AUX       0.96      1.00      0.98       970
      CCONJ       0.95      0.92      0.94      3268
        DET       0.85      0.92      0.88      3630
       NOUN       0.70      0.76      0.73     24297
        NUM       0.93      0.74      0.82      3936
       PART       0.92      0.70      0.80       532
       PRON       0.96      0.80      0.87      4296
      PROPN       0.78      0.70      0.74     20432
      SCONJ       0.65      0.66      0.66      1327
        SYM       0.00      0.00      0.00       222
       VERB       0.74      0.86      0.80     10989
          X       1.00      0.11      0.21        35

avg / total       0.78      0.78      0.77     93075
```
</details>

<details><summary>XGB</summary>

```text
             precision    recall  f1-score   support

        ADJ       0.78      0.66      0.71       462
        ADP       0.94      0.95      0.95      1216
        ADV       0.84      0.85      0.84       460
        AUX       0.99      1.00      0.99        91
      CCONJ       0.99      0.93      0.96       343
        DET       0.94      0.94      0.94       401
       NOUN       0.80      0.82      0.81      2668
        NUM       0.77      0.93      0.84       463
       PART       0.88      0.88      0.88        58
       PRON       0.97      0.95      0.96       492
      PROPN       0.79      0.77      0.78      2330
      SCONJ       0.75      0.75      0.75       142
        SYM       0.73      0.27      0.39        30
       VERB       0.92      0.91      0.92      1182
          X       0.00      0.00      0.00         4

avg / total       0.85      0.85      0.85     10342
```
</details>

<details><summary>Char</summary>

```text

             precision    recall  f1-score   support

       NOUN       0.74      0.82      0.78      2709
        ADP       0.95      0.96      0.95      1202
        NUM       0.92      0.92      0.92       448
       VERB       0.92      0.90      0.91      1183
      PROPN       0.76      0.73      0.74      2233
      CCONJ       0.98      0.94      0.96       375
        ADJ       0.71      0.47      0.56       453
       PRON       0.93      0.94      0.94       528
        ADV       0.84      0.75      0.79       470
        AUX       0.99      1.00      1.00       124
        DET       0.90      0.92      0.91       397
      SCONJ       0.64      0.76      0.69       143
       PART       0.77      0.89      0.82        55
        SYM       1.00      0.85      0.92        20
          X       0.00      0.00      0.00         2

avg / total       0.83      0.83      0.82     10342

```
</details>

<details><summary>Word</summary>

```text

             precision    recall  f1-score   support

        ADJ       1.00      1.00      1.00     22427
        ADP       1.00      1.00      1.00     59872
        ADV       1.00      1.00      1.00     23826
        AUX       1.00      1.00      1.00      5226
      CCONJ       1.00      1.00      1.00     18472
        DET       1.00      1.00      1.00     20202
       NOUN       1.00      1.00      1.00    135690
        NUM       1.00      1.00      1.00     21572
       PART       1.00      1.00      1.00      2934
       PRON       1.00      1.00      1.00     23867
      PROPN       1.00      1.00      1.00    112922
      SCONJ       1.00      1.00      1.00      7318
        SYM       1.00      1.00      1.00      1337
       VERB       1.00      1.00      1.00     61009
          X       0.99      0.98      0.99       176

avg / total       1.00      1.00      1.00    516850

```
</details>

<details><summary>Concat</summary>

```text

              precision    recall  f1-score   support

       OTHER       1.00      1.00      1.00    236000
         law       1.00      0.99      1.00       472
    location       1.00      1.00      1.00     10303
organization       1.00      1.00      1.00     12525
      person       1.00      1.00      1.00     19828
    quantity       1.00      1.00      1.00      6599
        time       1.00      1.00      1.00      6273

 avg / total       1.00      1.00      1.00    292000


```
</details>

## <a name="language_detection" href="#language_detection">#</a> Language Detection

Higher is better. The accuracy tested on 20% of the dataset. 80% of it to train, 20% of it to test.

<p align="left">
    <img src="http://huseinhouse.com/img/language-detection.png" width="60%" />
</p>

<details><summary>Multinomial</summary>

```text
             precision    recall  f1-score   support

      OTHER       1.00      0.98      0.99     20148
        eng       0.98      1.00      0.99     19935
        ind       0.91      0.49      0.64      2350
        zlm       0.94      0.99      0.97     18785

avg / total       0.97      0.97      0.97     61218
```
</details>

<details><summary>XGB</summary>

```text
             precision    recall  f1-score   support

      OTHER       1.00      1.00      1.00     16045
        eng       1.00      1.00      1.00     16101
        ind       0.99      0.96      0.98      2378
        zlm       0.99      1.00      1.00     14459

avg / total       1.00      1.00      1.00     48983
```
</details>

## <a name="pos_entities_recognition" href="#pos_entities_recognition">#</a> POS-Entities Recognition

Higher is better. The accuracy tested on 100% of the dataset, same goes during training session.

<p align="left">
    <img src="http://huseinhouse.com/img/entities-pos-comparsion.png" width="60%" />
</p>

<details><summary>Dynamic</summary>

```text
             precision    recall  f1-score   support

       TIME       0.74      0.82      0.78       474
        ART       0.95      0.96      0.96     11530
          I       0.86      0.80      0.83      1347
        LOC       0.88      0.90      0.89       174
        ORG       0.53      0.72      0.61       367
        PRN       0.65      0.80      0.72       173
        PAD       0.70      0.55      0.61       144
       NORP       0.72      0.60      0.65       575
        DOC       0.77      0.71      0.74        85
          O       0.86      0.51      0.64       105
      EVENT       0.00      0.00      0.00         1
        LAW       1.00      1.00      1.00         1

avg / total       0.91      0.91      0.91     14976

             precision    recall  f1-score   support

         GN       0.91      0.96      0.94      8478
         KJ       0.96      0.95      0.96       109
         NO       0.97      0.71      0.82      2606
       NORP       0.95      0.99      0.97      1170
         KP       0.98      0.99      0.99       374
          O       0.53      0.68      0.59       204
       ARAH       0.84      0.99      0.91       660
    KPEMERI       0.98      0.97      0.98       641
         KB       0.98      0.99      0.98       287
    PISAHAN       0.00      0.00      0.00        11
       NAFI       1.00      0.98      0.99       144
         KA       0.88      1.00      0.93         7
         KS       0.93      0.93      0.93       103
         KH       1.00      1.00      1.00        53
   KPENGUAT       0.95      0.98      0.97        58
   KPENEGAS       0.71      1.00      0.83         5
         KT       0.97      0.93      0.95        30
        PAD       1.00      1.00      1.00        11
         KN       0.83      0.79      0.81        19
         KM       0.00      0.00      0.00         1
 KETERANGAN       1.00      0.50      0.67         4
       SUKU       0.33      1.00      0.50         1

avg / total       0.92      0.92      0.92     14976

```
</details>

<details><summary>Static</summary>

```text
             precision    recall  f1-score   support

      EVENT       0.95      0.96      0.96      9443
       TIME       0.99      0.99      0.99    230666
        ORG       0.97      0.97      0.97     26911
        ART       0.97      0.98      0.98      3480
        FAC       0.94      0.89      0.92      7340
          O       0.88      0.97      0.92      3460
        LAW       0.89      0.91      0.90      2880
        LOC       0.95      0.94      0.95     11500
       NORP       0.86      0.97      0.91      1700
        PRN       0.96      0.96      0.96      2100
        DOC       0.80      0.80      0.80        20
          I       0.87      1.00      0.93        20

avg / total       0.98      0.98      0.98    299520

             precision    recall  f1-score   support

    PISAHAN       0.98      0.99      0.98    169539
   KPENEGAS       0.98      0.98      0.98      2159
       NAFI       0.99      0.92      0.95     52116
         KP       0.99      1.00      0.99     23392
       NORP       0.99      1.00      1.00      7474
         GN       0.72      0.97      0.82      4080
         KN       0.95      0.99      0.97     13200
       ARAH       0.99      0.99      0.99     12860
        KPA       1.00      1.00      1.00      5756
       SUKU       0.99      0.39      0.56       220
         NO       1.00      0.99      0.99      2880
         KH       0.97      0.86      0.91       140
         KS       0.99      0.98      0.99      2064
          O       1.00      0.99      0.99      1060
        PAD       0.98      0.98      0.98      1160
 KETERANGAN       0.95      0.95      0.95       100
         KM       0.98      0.96      0.97       600
         KJ       1.00      0.99      0.99       220
         KB       0.80      0.93      0.86       380
         KT       1.00      0.65      0.79        20
   KPENGUAT       0.94      0.95      0.94        80
    KPEMERI       0.94      0.85      0.89        20

avg / total       0.98      0.98      0.98    299520

```
</details>

<details><summary>Attention</summary>

```text
             precision    recall  f1-score   support

        PAD       0.97      1.00      0.98      9443
        FAC       1.00      1.00      1.00    230686
       TIME       1.00      0.99      1.00     26911
        PRN       1.00      1.00      1.00      3480
        ORG       1.00      0.99      0.99      7340
        LOC       0.99      1.00      0.99      3460
        LAW       1.00      0.99      0.99      2880
        DOC       0.99      1.00      0.99     11500
          O       1.00      1.00      1.00      1700
      EVENT       1.00      1.00      1.00      2100
        ART       1.00      1.00      1.00        20

avg / total       1.00      1.00      1.00    299520

             precision    recall  f1-score   support

         KB       0.99      1.00      1.00    169539
         KT       1.00      1.00      1.00      2159
       ARAH       1.00      0.98      0.99     52116
   KPENEGAS       1.00      1.00      1.00     23392
         KJ       1.00      1.00      1.00      7474
        KPA       0.97      1.00      0.98      4080
         GN       1.00      1.00      1.00     13200
       SUKU       1.00      1.00      1.00     12860
         NO       1.00      1.00      1.00      5756
 KETERANGAN       1.00      0.95      0.97       220
         KA       1.00      1.00      1.00      2880
         KM       1.00      1.00      1.00       140
        PAD       1.00      1.00      1.00      2064
    KPEMERI       1.00      1.00      1.00      1060
       NAFI       1.00      0.99      1.00      1160
         KS       1.00      1.00      1.00       100
         KP       0.99      1.00      1.00       600
          O       1.00      0.97      0.99       220
         KN       0.95      1.00      0.97       380
   KPENGUAT       1.00      0.50      0.67        20
         KH       0.99      1.00      0.99        80
    PISAHAN       1.00      1.00      1.00        20

avg / total       1.00      1.00      1.00    299520

```
</details>

## <a name="sentiment_analysis" href="#sentiment_analysis">#</a> Sentiment Analysis

Higher is better. The accuracy tested on 20% of the dataset. 80% of it to train, 20% of it to test.

<p align="left">
    <img src="http://huseinhouse.com/img/sentiment-comparison.png" width="60%" />
</p>

<details><summary>multinomial</summary>

```text

             precision    recall  f1-score   support

   negative       0.77      0.60      0.67      1347
   positive       0.70      0.84      0.77      1509

avg / total       0.73      0.73      0.72      2856


```
</details>

<details><summary>XGB</summary>

```text


             precision    recall  f1-score   support

   negative       0.70      0.64      0.67      1332
   positive       0.71      0.76      0.73      1524

avg / total       0.71      0.71      0.70      2856


```
</details>

<details><summary>Bahdanau</summary>

```text

             precision    recall  f1-score   support

   negative       0.63      0.63      0.63      1320
   positive       0.68      0.68      0.68      1536

avg / total       0.66      0.66      0.66      2856

```
</details>

<details><summary>Bidirectional</summary>

```text

             precision    recall  f1-score   support

   negative       0.68      0.64      0.66      1350
   positive       0.69      0.74      0.71      1506

avg / total       0.69      0.69      0.69      2856


```
</details>

<details><summary>Luong</summary>

```text

             precision    recall  f1-score   support

   negative       0.61      0.64      0.63      1351
   positive       0.66      0.63      0.65      1505

avg / total       0.64      0.64      0.64      2856


```
</details>

<details><summary>Hierarchical</summary>

```text

             precision    recall  f1-score   support

   negative       0.65      0.69      0.67      1289
   positive       0.73      0.70      0.71      1567

avg / total       0.70      0.69      0.69      2856


```
</details>

<details><summary>Fast-text</summary>

```text

             precision    recall  f1-score   support

   negative       0.70      0.68      0.69      1342
   positive       0.72      0.74      0.73      1514

avg / total       0.71      0.71      0.71      2856



```
</details>

## <a name="toxicity_analysis" href="#toxicity_analysis">#</a> Toxicity Analysis

Higher is better. The accuracy tested on 20% of the dataset. 80% of it to train, 20% of it to test.

<p align="left">
    <img src="http://huseinhouse.com/img/toxicity.png" width="60%" />
</p>

<details><summary>logistics regression</summary>

```text
             precision    recall  f1-score   support

          0       0.81      0.52      0.63       805
          1       0.44      0.35      0.39        88
          2       0.76      0.49      0.59       460
          3       0.00      0.00      0.00        32
          4       0.68      0.47      0.56       420
          5       0.15      0.09      0.11        68

avg / total       0.71      0.47      0.56      1873
```
</details>

<details><summary>fast-text</summary>

```text
             precision    recall  f1-score   support

          0       0.78      0.63      0.69       817
          1       0.58      0.19      0.28        81
          2       0.79      0.61      0.69       427
          3       0.00      0.00      0.00        30
          4       0.72      0.50      0.59       398
          5       0.00      0.00      0.00        80

avg / total       0.71      0.54      0.61      1833
```
</details>

## <a name="word2vec" href="#word2vec">#</a> Word2Vec

Lower is better. The accuracy tested on 10% of the dataset. 90% of it to train, 10% of it to test.

<p align="left">
    <img src="http://huseinhouse.com/img/word2vec.png" width="60%" />
</p>

<details><summary>32</summary>

```text
epoch 492, total batch 1896289, train loss 2.915955, val loss 2.973571
epoch 493, total batch 1900074, train loss 2.921940, val loss 2.975887
epoch 494, total batch 1903859, train loss 2.920540, val loss 2.977611
epoch 495, total batch 1907644, train loss 2.913513, val loss 2.982399
epoch 496, total batch 1911429, train loss 2.921449, val loss 2.982462
epoch 497, total batch 1915214, train loss 2.914017, val loss 2.973390
epoch 498, total batch 1918999, train loss 2.915328, val loss 2.980059
epoch 499, total batch 1922784, train loss 2.910188, val loss 2.974605
epoch 500, total batch 1926569, train loss 2.908618, val loss 2.975044
```
</details>

<details><summary>64</summary>

```text
epoch 492, total batch 1896289, train loss 2.428904, val loss 2.536078
epoch 493, total batch 1900074, train loss 2.416425, val loss 2.540429
epoch 494, total batch 1903859, train loss 2.431385, val loss 2.531617
epoch 495, total batch 1907644, train loss 2.432521, val loss 2.533105
epoch 496, total batch 1911429, train loss 2.435830, val loss 2.538331
epoch 497, total batch 1915214, train loss 2.421521, val loss 2.536522
epoch 498, total batch 1918999, train loss 2.422768, val loss 2.538185
epoch 499, total batch 1922784, train loss 2.417379, val loss 2.538039
epoch 500, total batch 1926569, train loss 2.411049, val loss 2.537803
```
</details>

<details><summary>128</summary>

```text
epoch 492, total batch 1896289, train loss 1.550982, val loss 1.678367
epoch 493, total batch 1900074, train loss 1.558194, val loss 1.674935
epoch 494, total batch 1903859, train loss 1.550652, val loss 1.677251
epoch 495, total batch 1907644, train loss 1.554524, val loss 1.670573
epoch 496, total batch 1911429, train loss 1.555830, val loss 1.669528
epoch 497, total batch 1915214, train loss 1.545265, val loss 1.675812
epoch 498, total batch 1918999, train loss 1.558175, val loss 1.680172
epoch 499, total batch 1922784, train loss 1.552478, val loss 1.668659
epoch 500, total batch 1926569, train loss 1.553616, val loss 1.667981
```
</details>

<details><summary>256</summary>

```text
epoch 492, total batch 1896289, train loss 0.755823, val loss 0.820463
epoch 493, total batch 1900074, train loss 0.760366, val loss 0.826154
epoch 494, total batch 1903859, train loss 0.751555, val loss 0.824993
epoch 495, total batch 1907644, train loss 0.761997, val loss 0.826215
epoch 496, total batch 1911429, train loss 0.762228, val loss 0.828290
epoch 497, total batch 1915214, train loss 0.747179, val loss 0.824756
epoch 498, total batch 1918999, train loss 0.761686, val loss 0.824705
epoch 499, total batch 1922784, train loss 0.753307, val loss 0.820460
epoch 500, total batch 1926569, train loss 0.750132, val loss 0.824536
```
</details>

<details><summary>512</summary>

```text
epoch 492, total batch 1896289, train loss 0.207178, val loss 0.224474
epoch 493, total batch 1900074, train loss 0.207304, val loss 0.225606
epoch 494, total batch 1903859, train loss 0.209121, val loss 0.231178
epoch 495, total batch 1907644, train loss 0.208782, val loss 0.225370
epoch 496, total batch 1911429, train loss 0.208007, val loss 0.224810
epoch 497, total batch 1915214, train loss 0.206691, val loss 0.222952
epoch 498, total batch 1918999, train loss 0.205180, val loss 0.222757
epoch 499, total batch 1922784, train loss 0.204490, val loss 0.221926
epoch 500, total batch 1926569, train loss 0.205564, val loss 0.221980
```
</details>