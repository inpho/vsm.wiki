This page illustrates one simple example of LDA analysis using a text downloadable from the Project Gutenberg. As an example, we choose Descartes' [selections from the Principles of Philosophy](http://www.gutenberg.org/ebooks/4391). Download the plain text file and place it in a working directory with an appropriate name (here we call it `descartes.txt`). If necessary, you can cut off the proviso and save the main text only.
 
First we create a corpus file using `file_corpus`. Type following lines in ipython session (or in ip notebook).
```
In [1]: from vsm.util.corpustools import file_corpus

In [2]: c = file_corpus('descartes.txt')
Computing collection frequencies
Selecting words of frequency <= 1
Removing stop words
Rebuilding corpus
Recomputing token breaks: paragraph
Recomputing token breaks: sentence
```

Now the corpus is created, as we can see by
```
In [3]: c
Out[3]: <vsm.corpus.Corpus at 0x10867bcd0>
```

A corpus making tool tokenizes the text at several levels, which are referred to as `context_type`. Available context type(s) can be checked by: 
```
In [4]: c.context_types
Out[4]: ('paragraph', 'sentence')
```

Next, we create an LDA model with this corpus. Import an LDA as
```
In [5]: from vsm.model.ldagibbs import LDAGibbs as LDA
```

In creating an LDA model, we must specify (1) context type that LDA regard as one document and (2) the number of topics in the model. Here we choose 'paragraph' as context and fix the topic number to 10.
```
In [6]: m = LDA(c, context_type='paragraph', K=10)
```

Now we are ready to run an LDA analysis on the text. Let's try 30 iterations first. This should take several minutes depending on environment.
```
In [7]: m.train(itr=30)
iteration 29
```

We can continue to sample further to get a better convergence.
```
In [8]: m.train(itr=70)
iteration 99
```

The model can be saved for a later analysis or training. 
```
In [9]: m.save('descartes')
Saving LDA-Gibbs model to descartes
```
This creates a file `descartes.npz`. To load the saved model,
```
In [10]: m2 = LDA.load('descartes.npz')
Loading LDA-Gibbs data from descartes.npz
```



***


Now, let's check the result of our LDA analysis. To do this, we create a viewer object
```
In [8]: from vsm.viewer.ldagibbsviewer import LDAGibbsViewer as LDAViewer

In [9]: v = LDAViewer(c, m)
```

First, let's plot the log probabilities (not available on remote ipython session).  
```
In [10]: v.logp_plot()
Out[10]: <module 'matplotlib.pyplot' from '/Library/Python/2.7/site-packages/matplotlib-1.3.x-py2.7-macosx-10.8-intel.egg/matplotlib/pyplot.pyc'>
```
[img here]

The chain seems to be roughly converged. Now we can examine the text in various ways....

