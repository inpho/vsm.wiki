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

# View topics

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
Let's see the top 6 topics from this list using `k_indices` in `topics` method. 
```
$ v.topics(k_indices=[2, 89, 79, 93, 21, 83])
```
<table style="margin: 0"><tr><th style="text-align: center; background: #CEE3F6" colspan			="11">Topics Sorted by Index</th></tr><tr><th style="text-align: center; background: #EFF2FB;" 					>Topic</th><th style="text-align: center; background: #EFF2FB;" 					>Words</th></tr><tr><td style="padding-left:0.75em;">2</td><td> motion, newton, space, bodies, force, body, matter, atoms, leibniz, forces                                                                                            </td></tr><tr><td style="padding-left:0.75em;">89</td><td> soul, knowledge, human, body, natural, nature, matter, things, mind, material                                                                                          </td></tr><tr><td style="padding-left:0.75em;">79</td><td> time, change, infinite, past, temporal, sequence, state, finite, chance, future                                                                                            </td></tr><tr><td style="padding-left:0.75em;">93</td><td> spacetime, theory, relativity, einstein, field, physical, physics, quantum, general, space                                                                                             </td></tr><tr><td style="padding-left:0.75em;">21</td><td> energy, bohr, principle, quantum, entropy, state, mechanics, correspondence, boltzmann, theory                                                                                            </td></tr><tr><td style="padding-left:0.75em;">83</td><td> descartes, god, leibniz, spinoza, substance, ideas, mind, malebranche, nature, substances                                                                                        </td></tr></table>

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

Topic 76 looks phycology, whereas topic 19 is about theology. 
So we see that "anthropomorphism" is discussed at least in these two contexts. 
This makes sense, for in phycology it is often discussed whether one can legitimately project human abilities to animals, whereas in theology the anthropomorphism has been a traditional contention in the god-human relationship.
 


# Cluster topics
When there are lot of topics, one may have a group of related topics. 
In such cases, it is useful to see clusters of topics. 
Our LDA viewer supports k-means, spectral clustering and affinity propagation as clustering algorithms. 
For a description of each algorithm see e.g. [here](http://scikit-learn.org/stable/modules/clustering.html).

Here we use k-means to illustrate topic clusters in our LDA model. 
k-means algorithm requires cluster number to be fixed. We choose 10 clusters. 
```
$ v.cluster_topics(method='k-means', n_clusters=10)
Initialization complete
Iteration 0, inertia 149.883810088
Iteration 1, inertia 84.901591324
Iteration 2, inertia 84.7033890556
Iteration 3, inertia 84.4245218161
Converged to similar centers at iteration 3

[[2, 11, 16, 18, 21, 67, 72, 73, 79, 80, 97],
 [15, 17, 20, 24, 29, 30, 35, 38, 41, 43, 45, 56, 58, 65, 74, 78, 85, 87, 96, 99],
 [13, 28, 36, 51, 59, 75, 92, 93],
 [1, 6, 9, 31, 47, 48, 52, 70, 82, 88, 91],
 [5, 12, 42, 46, 55, 64, 84, 90],
 [3, 23, 37, 54, 68],
 [4, 7, 10, 22, 25, 27, 33, 34, 40, 50, 53, 57, 61, 63, 76, 86, 89, 98],
 [19, 69, 83],
 [0, 14, 26, 39, 60, 62, 66, 77, 81, 94, 95],
 [8, 32, 44, 49, 71]]
```


