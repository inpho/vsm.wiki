The previous tutorial (link here) illustrated various methods to examine topics in an estimated LDA model. 
In this document we focus on the analysis of documents using LDA.
As before, we use the 100-topics LDA model trained with the [Stanford Encyclopedia of Philosophy](http://plato.stanford.edu/), and assume the viewer object 'v' is created from an appropriate corpus and a model. 

# Exploring documents

LDA provides powerful methods to search, sort and relate documents in the corpus. 

As a first step, we illustrate how to find documents that are related to a particular topic or topics. 
Suppose we are interested in articles in the whole SEP that deals with the classical physics. 
To find them we use `sim_top_doc`. 
As we have seen before (LINK HERE) in our model the classical physics is featured in topic 2. 
So we look for documents related to topic 2:
```
$ v.sim_top_doc([2])
```
<table style="margin: 0"><tr><th style="text-align: center; background: #CEE3F6" colspan		        ="2">Topics: 2</th></tr><tr><th style="text-align: center; background: #EFF2FB; ">Document			</th><th style="text-align: center; background: #EFF2FB; ">Prob			</th></tr><tr><td>newton-principia.txt                        </td><td>0.92416   </td></tr><tr><td>newton-stm.txt                              </td><td>0.91340   </td></tr><tr><td>descartes-physics.txt                       </td><td>0.89946   </td></tr><tr><td>leibniz-physics.txt                         </td><td>0.87209   </td></tr><tr><td>atomism-modern.txt                          </td><td>0.85466   </td></tr><tr><td>newton-philosophy.txt                       </td><td>0.84752   </td></tr><tr><td>galileo.txt                                 </td><td>0.82841   </td></tr><tr><td>spacetime-theories.txt                      </td><td>0.81533   </td></tr><tr><td>copernicus.txt                              </td><td>0.76159   </td></tr><tr><td>gassendi.txt                                </td><td>0.70505   </td></tr></table>
The table lists the top 10 relevant documents, with the corresponding probabilities as a measure of relevance. 

One can also use a set of topics as a query. 
For example, suppose we are interested not only in the classical physics but in the physics in general. 
For this purpose we may first run `sim_top_top([2])` and then use the result (i.e. a set of topics similar to topic 2) as a query for `sim_top_doc`.
Here, we use the top 6 topics most related to topic 2 as a query.
```
$ query, prob = zip(*v.sim_top_top([2])[:5])

$ query
(2, 89, 79, 93, 21)

$ v.sim_top_doc(query)
```
<table style="margin: 0"><tr><th style="text-align: center; background: #CEE3F6" colspan		        ="2">Topics: 2, 89, 79, 93, 21</th></tr><tr><th style="text-align: center; background: #EFF2FB; ">Document			</th><th style="text-align: center; background: #EFF2FB; ">Prob			</th></tr><tr><td>spacetime-iframes.txt                       </td><td>0.58719   </td></tr><tr><td>time-machine.txt                            </td><td>0.54281   </td></tr><tr><td>spacetime-theories.txt                      </td><td>0.52951   </td></tr><tr><td>arabic-islamic-natural.txt                  </td><td>0.50608   </td></tr><tr><td>spacetime-bebecome.txt                      </td><td>0.49068   </td></tr><tr><td>equivME.txt                                 </td><td>0.48692   </td></tr><tr><td>time-thermo.txt                             </td><td>0.48065   </td></tr><tr><td>causation-backwards.txt                     </td><td>0.47840   </td></tr><tr><td>spacetime-convensimul.txt                   </td><td>0.47770   </td></tr><tr><td>spacetime-singularities.txt                 </td><td>0.46816   </td></tr></table>

Note that this time the list contains documents on more general issues.



In LDA, each document assigns probabilities over topics, and thus can be located in the K-dimensional real space, where K is the total number of topics in the model. 
Similarity among topics can thus be defined in this space. 
Currently our similarity function uses cosine values so that two documents with a high cosine value is judged as `similar`. 

To look for documents similar to 'descartes.txt'. Use
```
$ v.sim_doc_doc('descartes.txt')
```
<table style="margin: 0"><tr><th style="text-align: center; background: #CEE3F6" colspan		        ="2">Documents: </th></tr><tr><th style="text-align: center; background: #EFF2FB; ">Document			</th><th style="text-align: center; background: #EFF2FB; ">Cosine			</th></tr><tr><td>descartes.txt                               </td><td>1.00000   </td></tr><tr><td>desgabets.txt                               </td><td>0.93482   </td></tr><tr><td>henricus-regius.txt                         </td><td>0.90705   </td></tr><tr><td>legrand.txt                                 </td><td>0.90498   </td></tr><tr><td>margaret-cavendish.txt                      </td><td>0.84320   </td></tr><tr><td>leibniz.txt                                 </td><td>0.83812   </td></tr><tr><td>malebranche.txt                             </td><td>0.83744   </td></tr><tr><td>cordemoy.txt                                </td><td>0.82133   </td></tr><tr><td>john-norris.txt                             </td><td>0.79888   </td></tr><tr><td>spinoza-physics.txt                         </td><td>0.79842   </td></tr></table>

These are documents that are related to Descartes.
But sometimes we are not interested in the overall similarity, but in documents similar to Descartes _with respect to some aspects_. 
For example, we may want to find those articles in the SEP that are similar to Descartes with respect to their treatment of the classical physics.
This amounts to calculating similarity within particular dimensions of the K real space. 
`sim_doc_doc` allows this with `k_indices` argument:
```
$ v.sim_doc_doc('descartes.txt',k_indices=[2])
```
<table style="margin: 0"><tr><th style="text-align: center; background: #CEE3F6" colspan		        ="2">Documents: </th></tr><tr><th style="text-align: center; background: #EFF2FB; ">Document			</th><th style="text-align: center; background: #EFF2FB; ">Cosine			</th></tr><tr><td>newton-principia.txt                        </td><td>0.92416   </td></tr><tr><td>newton-stm.txt                              </td><td>0.91340   </td></tr><tr><td>descartes-physics.txt                       </td><td>0.89946   </td></tr><tr><td>leibniz-physics.txt                         </td><td>0.87209   </td></tr><tr><td>atomism-modern.txt                          </td><td>0.85466   </td></tr><tr><td>newton-philosophy.txt                       </td><td>0.84752   </td></tr><tr><td>galileo.txt                                 </td><td>0.82841   </td></tr><tr><td>spacetime-theories.txt                      </td><td>0.81533   </td></tr><tr><td>copernicus.txt                              </td><td>0.76159   </td></tr><tr><td>gassendi.txt                                </td><td>0.70505   </td></tr></table>



sim_doc_doc

simmat_docs

# Exploring words

word_topics

sim_word_word
