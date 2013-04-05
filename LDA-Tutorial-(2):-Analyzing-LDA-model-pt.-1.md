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


