In this page we illustrate various ways to analyze a trained LDA model. As an example, we use a sample model made [here](https://github.com/inpho/vsm/wiki/LDA-Tutorial:-Making-corpus).

First, we load both a corpus and a trained LDA model.
```
In [1]: from vsm.util.corpustools import Corpus

In [2]: c = Corpus.load('descartes_corpus.npz')
Loading corpus from descartes_corpus.npz

In [3]: from vsm.model.ldagibbs import LDAGibbs as LDA

In [4]: m = LDA.load('descartes.npz')
Loading LDA-Gibbs data from descartes.npz
```

To analyze an LDA model, we create a viewer object from the corpus and the model:
```
In [5]: from vsm.viewer.ldagibbsviewer import LDAGibbsViewer as LDAViewer

In [6]: v = LDAViewer(c, m)
```

First, let's plot the log probabilities (not available on remote ipython session).  
```
In [10]: v.logp_plot()
Out[10]: <module 'matplotlib.pyplot' from '/Library/Python/2.7/site-packages/matplotlib-1.3.x-py2.7-macosx-10.8-intel.egg/matplotlib/pyplot.pyc'>
```
[img here]

The chain seems to be roughly converged. 

To see the topics, type
```
In [11]: print v.topics()

------------------------------
    Topics Sorted by Index    
------------------------------
           Topic 0            
------------------------------
Word                Prob      
------------------------------
modes               0.02540   
motion              0.02461   
parts               0.02064   
figure              0.01667   
bodies              0.01509   
figures             0.01429   
things              0.01429   
consider            0.01429   
also                0.01350   
motions             0.01350   
  ..                   ..
  ..                   ..
```
Or in ip notebook, a simple command `v.topics()` gives a nice html table.

It seems topic 0 is related to physics. Suppose we are interested in similar topics. To see similarities between topics, we use `sim_top_top`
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