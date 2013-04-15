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

# Topic viewing

To see all topics in the model, type
```
$ print v.topics()
```
This gives a list of all topics, each of which is a list of words and corresponding probabilities. In an ip notebook, `v.topics()` gives a nice html table:

<table><tr><th style="text-align: center; background: #A9D0F5;		fontsize: 14px;" colspan="6"> Topics Sorted by Index </th></tr><tr><th style="text-align: center; background: #CEE3F6;"		 colspan="2">Topic 0</th><th style="text-align: center; background: #CEE3F6;"		 colspan="2">Topic 1</th><th style="text-align: center; background: #CEE3F6;"		 colspan="2">Topic 2</th></tr><tr><th style="text-align: center; background: #EFF2FB;">				Word</th><th style="text-align: center; background: #EFF2FB;">				Prob</th><th style="text-align: center; background: #EFF2FB;">				Word</th><th style="text-align: center; background: #EFF2FB;">				Prob</th><th style="text-align: center; background: #EFF2FB;">				Word</th><th style="text-align: center; background: #EFF2FB;">				Prob</th></tr><tr><td>medieval</td><td>0.01971</td><td>one</td><td>0.04451</td><td>motion</td><td>0.04242</td></tr><tr><td>abelard</td><td>0.01298</td><td>see</td><td>0.01712</td><td>newton</td><td>0.02785</td></tr><tr><td>william</td><td>0.01152</td><td>example</td><td>0.01708</td><td>space</td><td>0.01944</td></tr><tr><td>socrates</td><td>0.01084</td><td>may</td><td>0.01640</td><td>bodies</td><td>0.01890</td></tr><tr><td>john</td><td>0.01016</td><td>way</td><td>0.01537</td><td>force</td><td>0.01337</td></tr><tr><td>ockham</td><td>0.00981</td><td>might</td><td>0.01476</td><td>body</td><td>0.01236</td></tr><tr><td>de</td><td>0.00954</td><td>many</td><td>0.01405</td><td>matter</td><td>0.01198</td></tr><tr><td>bacon</td><td>0.00952</td><td>different</td><td>0.01374</td><td>atoms</td><td>0.01132</td></tr><tr><td>boethius</td><td>0.00908</td><td>kind</td><td>0.01362</td><td>leibniz</td><td>0.00939</td></tr><tr><td>century</td><td>0.00892</td><td>things</td><td>0.01315</td><td>forces</td><td>0.00937</td></tr></table>


To see specific topics, use `k_indices` as
```
$ print v.topics(k_indices=[2,6,13])
```
which lists just three topics, 2, 6 and 13.



# Find similar topics

It seems topic 2 is related to the modern physics. Are there other topics similar to it? To see similarities between topics, we use `sim_top_top`
```
$ print v.sim_top_top([2])
--------------------
     Topics: 2
--------------------
Topic     Cosine
--------------------
2         1.00000
89        0.20470
79        0.20083
93        0.19487
21        0.17824
83        0.16438
75        0.11835
36        0.10747
51        0.09974
73        0.09409
```
Let's see the top 6 topics from this list using `k_indices` in `topics` method. Also, we can modify the number of words printed for each topic with `print_len`.
```
$ v.topics(k_indices=[2, 89, 79, 93, 21, 83], print_len=5)
```
<table><tr><th style="text-align: center; background: #A9D0F5;		fontsize: 14px;" colspan="6"> Topics Sorted by Index </th></tr><tr><th style="text-align: center; background: #CEE3F6;"		 colspan="2">Topic 89</th><th style="text-align: center; background: #CEE3F6;"		 colspan="2">Topic 79</th><th style="text-align: center; background: #CEE3F6;"		 colspan="2">Topic 93</th></tr><tr><th style="text-align: center; background: #EFF2FB;">				Word</th><th style="text-align: center; background: #EFF2FB;">				Prob</th><th style="text-align: center; background: #EFF2FB;">				Word</th><th style="text-align: center; background: #EFF2FB;">				Prob</th><th style="text-align: center; background: #EFF2FB;">				Word</th><th style="text-align: center; background: #EFF2FB;">				Prob</th></tr><tr><td>soul</td><td>0.02765</td><td>time</td><td>0.05255</td><td>spacetime</td><td>0.02335</td></tr><tr><td>knowledge</td><td>0.02328</td><td>change</td><td>0.01242</td><td>theory</td><td>0.02024</td></tr><tr><td>human</td><td>0.02231</td><td>infinite</td><td>0.01222</td><td>relativity</td><td>0.01875</td></tr><tr><td>body</td><td>0.02046</td><td>past</td><td>0.01072</td><td>einstein</td><td>0.01849</td></tr><tr><td>natural</td><td>0.01769</td><td>temporal</td><td>0.01028</td><td>field</td><td>0.01608</td></tr><tr><th style="text-align: center; background: #CEE3F6;"		 colspan="2">Topic 21</th><th style="text-align: center; background: #CEE3F6;"		 colspan="2">Topic 83</th><th style="text-align: center; background: #CEE3F6;"		 colspan="2">Topic 75</th></tr><tr><th style="text-align: center; background: #EFF2FB;">				Word</th><th style="text-align: center; background: #EFF2FB;">				Prob</th><th style="text-align: center; background: #EFF2FB;">				Word</th><th style="text-align: center; background: #EFF2FB;">				Prob</th><th style="text-align: center; background: #EFF2FB;">				Word</th><th style="text-align: center; background: #EFF2FB;">				Prob</th></tr><tr><td>energy</td><td>0.02049</td><td>descartes</td><td>0.04347</td><td>quantum</td><td>0.04533</td></tr><tr><td>bohr</td><td>0.01941</td><td>god</td><td>0.03003</td><td>state</td><td>0.02110</td></tr><tr><td>principle</td><td>0.01738</td><td>leibniz</td><td>0.03003</td><td>mechanics</td><td>0.01748</td></tr><tr><td>quantum</td><td>0.01710</td><td>spinoza</td><td>0.02542</td><td>theory</td><td>0.01497</td></tr><tr><td>entropy</td><td>0.01343</td><td>substance</td><td>0.01896</td><td>measurement</td><td>0.01369</td></tr></table>

Hence the topics related to the general/contemporary physics and the modern philosophy are judged as 'similar' to topic 2.


# Explore topics by document

In LDA, each document in the corpus is assigned with a probability distribution over topics, which characterizes the content of the document. Suppose we are interested in the SEP article on [Descartes](http://plato.stanford.edu/entries/descartes/), and ask which topics are discussed in it. For this we use `doc_topics`:
```
$ print v.doc_topics('descartes.txt')
-----------------------
Document: descartes.txt
-----------------------
Topic     Prob
-----------------------
83        0.21227
89        0.19220
82        0.10778
9         0.08628
2         0.08313
59        0.04773
70        0.04472
51        0.04415
48        0.04071
52        0.03239
```

Let's look at the top five topics
```
$ v.topics(k_indices=[83, 89, 82, 9, 2])
```
<table style="margin: 0"><tr><th style="text-align: center; background: #CEE3F6" colspan			="11">Topics Sorted by Index</th></tr><tr><th style="text-align: center; background: #EFF2FB;" 					>Topic</th><th style="text-align: center; background: #EFF2FB;" 					>Words</th></tr><tr><td style="padding-left:0.75em;">83</td><td> descartes, god, leibniz, spinoza, substance, ideas, mind, malebranche, nature, substances                                                                                        </td></tr><tr><td style="padding-left:0.75em;">89</td><td> soul, knowledge, human, body, natural, nature, matter, things, mind, material                                                                                          </td></tr><tr><td style="padding-left:0.75em;">82</td><td> work, published, first, time, new, one, years, also, could, book                                                                                              </td></tr><tr><td style="padding-left:0.75em;">9</td><td> would, even, whether, could, two, however, since, rather, another, also                                                                                              </td></tr><tr><td style="padding-left:0.75em;">2</td><td> motion, newton, space, bodies, force, body, matter, atoms, leibniz, forces                                                                                            </td></tr></table>



# Explore topics by words

One can also ask which topics are most relevant to a given word. 
This gives the contexts in which a particular word is used in the corpus. 
Take for example the word "anthropomorphism" and see which topics are related to this word. 

<table style="margin: 0"><tr><th style="text-align: center; background: #CEE3F6" colspan			="11">Sorted by Word Similarity</th></tr><tr><th style="text-align: center; background: #EFF2FB;" 					>Topic</th><th style="text-align: center; background: #EFF2FB;" 					>Words</th></tr><tr><td style="padding-left:0.75em;">76</td><td> behavior, psychology, cognitive, mental, human, mind, psychological, attention, imagery, animals                                                                                           </td></tr><tr><td style="padding-left:0.75em;">19</td><td> god, divine, world, human, religion, theological, power, christian, creation, nature                                                                                            </td></tr><tr><td style="padding-left:0.75em;">31</td><td> world, one, reality, within, experience, process, human, time, self, individual                                                                                        </td></tr></table>



