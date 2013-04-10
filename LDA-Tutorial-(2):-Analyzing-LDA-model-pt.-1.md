In this page we illustrate various ways to analyze a trained LDA model. As an example, we use a 100-topics LDA model trained with 1553 articles from the [Stanford Encyclopedia of Philosophy](http://plato.stanford.edu/).

First, we load both a corpus (`sep_corpus.npz`) and a trained LDA model (`sep_model.npz`).
```
$ from vsm.util.corpustools import Corpus
$ c = Corpus.load('sep_corpus.npz')
Loading corpus from descartes_corpus.npz

$ from vsm.model.ldagibbs import LDAGibbs as LDA
$ m = LDA.load('sep_model.npz')
Loading LDA-Gibbs data from descartes.npz
```

To analyze an LDA model, we create a viewer object from the corpus and the model:
```
$ from vsm.viewer.ldagibbsviewer import LDAGibbsViewer as LDAViewer
$ v = LDAViewer(c, m)
```

First, let's plot the log probabilities (not available on remote ipython session).  
```
$ v.logp_plot()
<module 'matplotlib.pyplot' from '/Library/Python/2.7/site-packages/matplotlib-1.3.x-py2.7-macosx-10.8-intel.egg/matplotlib/pyplot.pyc'>
```
[img here]

The chain seems to be roughly converged. 

To see the topics, type
```
$ print v.topics()
```
This gives a list of all topics, each of which is a list of words and corresponding probabilities. In an ip notebook, simply executing `v.topics()` gives a nice html table:

<table><tr><th style="text-align: center; background: #A9D0F5;		fontsize: 14px;" colspan="6"> Topics Sorted by Index </th></tr><tr><th style="text-align: center; background: #CEE3F6;"		 colspan="2">Topic 0</th><th style="text-align: center; background: #CEE3F6;"		 colspan="2">Topic 1</th><th style="text-align: center; background: #CEE3F6;"		 colspan="2">Topic 2</th></tr><tr><th style="text-align: center; background: #EFF2FB;">				Word</th><th style="text-align: center; background: #EFF2FB;">				Prob</th><th style="text-align: center; background: #EFF2FB;">				Word</th><th style="text-align: center; background: #EFF2FB;">				Prob</th><th style="text-align: center; background: #EFF2FB;">				Word</th><th style="text-align: center; background: #EFF2FB;">				Prob</th></tr><tr><td>medieval</td><td>0.01971</td><td>one</td><td>0.04451</td><td>motion</td><td>0.04242</td></tr><tr><td>abelard</td><td>0.01298</td><td>see</td><td>0.01712</td><td>newton</td><td>0.02785</td></tr><tr><td>william</td><td>0.01152</td><td>example</td><td>0.01708</td><td>space</td><td>0.01944</td></tr><tr><td>socrates</td><td>0.01084</td><td>may</td><td>0.01640</td><td>bodies</td><td>0.01890</td></tr><tr><td>john</td><td>0.01016</td><td>way</td><td>0.01537</td><td>force</td><td>0.01337</td></tr><tr><td>ockham</td><td>0.00981</td><td>might</td><td>0.01476</td><td>body</td><td>0.01236</td></tr><tr><td>de</td><td>0.00954</td><td>many</td><td>0.01405</td><td>matter</td><td>0.01198</td></tr><tr><td>bacon</td><td>0.00952</td><td>different</td><td>0.01374</td><td>atoms</td><td>0.01132</td></tr><tr><td>boethius</td><td>0.00908</td><td>kind</td><td>0.01362</td><td>leibniz</td><td>0.00939</td></tr><tr><td>century</td><td>0.00892</td><td>things</td><td>0.01315</td><td>forces</td><td>0.00937</td></tr></table>


To see specific topics, use `k_indices` as
```
$ print v.topics(k_indices=[2,6,13])
```
which lists just three topics, 2, 6 and 13.


It seems topic 2 is related to physics. Suppose we are interested in similar topics. To see similarities between topics, we use `sim_top_top`
```
In [10]: print v.sim_top_top([0])
--------------------
     Topics: 0
--------------------
Topic     Cosine
--------------------
0         1.00000
7         0.28439
3         0.27798
1         0.21964
8         0.21172
6         0.19896
9         0.19365
2         0.17880
4         0.16000
5         0.15860
```
Hence topics 7 and 3 are most related to topic 0. They can be viewed by
```
In [15]: print v.topics(k_indices=[7,3], print_len=5)
------------------------------
    Topics Sorted by Index
------------------------------
           Topic 7
------------------------------
Word                Prob
------------------------------
may                 0.02967
things              0.02655
bodies              0.01874
god                 0.01718
although            0.01640
------------------------------
           Topic 3
------------------------------
Word                Prob
------------------------------
substance           0.03839
extension           0.03165
body                0.02694
extended            0.02425
thing               0.01751
```