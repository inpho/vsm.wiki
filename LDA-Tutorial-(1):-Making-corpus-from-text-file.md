This page illustrates one simple example of LDA analysis using a text downloadable from the Project Gutenberg. As an example, we choose an English translation of Friedrich Nietzsche's [Beyond Good and Evil](http://www.gutenberg.org/ebooks/4363). Download the plain text file and place it in a working directory with an appropriate name (here we call it `nietzsche.txt`).
 
First we create a corpus file using `toy_corpus`. Type following lines in ipython session (or in ip notebook).
```
In [1]: from vsm.util.corpustools import toy_corpus

In [2]: c = toy_corpus('nietzsche.txt',is_filename=True)
Stop list is empty.
```

Now corpus file is created, as we can see by
```
In [3]: c
Out[3]: <vsm.corpus.Corpus at 0x10867bcd0>
```

Next, we create an LDA model with this corpus. Import an LDA as
```
In [4]: from vsm.model.ldagibbs import LDAGibbs as LDA
```

In creating an LDA model, we must specify how many topics it should contain. Here we fix the topic number to 10.
```
In [5]: m = LDA(c, context_type='document', K=10)
```

Now we are ready to run an LDA analysis on the text. Let's try 30 iterations first. This should take several minutes depending on environment.
```
In [6]: m.train(itr=30)
iteration 0
```

We can continue to sample further to get a better convergence.
```
In [7]: m.train(itr=70)
iteration 30
```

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



