# Tree probabilities
- Tutorial about context free grammar [PDF](https://courses.cs.washington.edu/courses/cse590a/09wi/pcfg.pdf)

# Expectation Maximization
- Short EM tutorial with a good visualization of the algorithm for a simple coin toss toy experiment [PDF](http://ai.stanford.edu/~chuongdo/papers/em_tutorial.pdf)
- Slides explaining Expectation maximization with multinomials as an example [PDF](http://cs.brown.edu/courses/csci1950-f/fall2009/docs/lecture_11-12.pdf)
- Paper about how the EM-algorithm connects to the variational inference [PDF](http://www.ssp.ece.upatras.gr/galatsanos/PAPERS/IPL_papers/sp_tutorial_2nd_revision.pdf)
- Explanation of using Naive Bayes model together with ML and EM [PDF](http://www.cs.columbia.edu/~mcollins/em.pdf)

# N-grams
- Kneser-Ney: State of the art smoothing [wikipedia](https://en.wikipedia.org/wiki/Kneser%E2%80%93Ney_smoothing)
- Stupid Backoff: Much easier to compute than Kneser-Ney: [pdf](http://www.aclweb.org/anthology/D07-1090.pdf)
- Jurafsky and Martin: about N-grams, has a good overview and a section about Kneser-Ney [PDF](https://web.stanford.edu/~jurafsky/slp3/4.pdf)
- Methods for smoothing [Website](https://beyondexpectations.quora.com/An-Intuitive-Explanation-of-Good-Turing-Smoothing)
- Good-Turing Estimate [PFD](https://www.cs.cornell.edu/courses/cs6740/2010sp/guides/lec11.pdf)
- OpenFST a framework for working with N-gram models [Website](http://www.openfst.org/twiki/bin/view/GRM/NGramQuickTour)

# Variational Inference

- Slides gining an introduction to variational inference with multinomial mixed model as example [PDF](https://wiki.inf.ed.ac.uk/twiki/pub/MLforNLP/WebHome/bkj-VBwalkthrough.pdf)
- Original PhD-thesis presenting the variational inference method [PDF](https://www.cse.buffalo.edu//faculty/mbeal/papers/beal03.pdf)

# Wordnet - similarity and information content
- Resnik similarity, a measure to determine semantic similarity between synsets by information content of least common subsumer. [PDF](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.41.6956&rep=rep1&type=pdf)

# Misc
- Embeddings on UD parsed data [PDF](http://www.aclweb.org/anthology/P14-2050)
- Trainomatic    
Uses BableNet to generate a training/evaluation set for word sense disambiguation  
[Website](http://trainomatic.org) [PDF](http://trainomatic.org/data/EMNLP_2017_PasiniNavigli.pdf)
- Context2vec   
A project which uses a LSTM network to learn a vector-context for words in a sentence. Probably can be modified to train on UD-tagged data? 
[PDF](http://www.aclweb.org/anthology/K16-1006)
[Github](https://github.com/orenmel/context2vec)
Modification of LSTM to work on tree structures [PDF](https://arxiv.org/pdf/1503.00075.pdf)

# Unix tips and tricks

- sort and uniq to generate ngrams [link](https://gist.github.com/fginter/2d4662faeef79acdb772)