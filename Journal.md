# Journal

## Week 6

### Todo
- [x] Do a write-up of the current statistical model
- [x] Add resources to the bibliography
- [x] Send specification of the information we need from UD-trees to Prasanth
- [x] Send wordnet sentences to prasanth
- [x] Evaluation methods
    * [x] Group sentences according to lemma
    * [x] Use the trainomatic data for evaluation
- [x] Investigate how we can reduce the number of parameters
    * [x] Look for clusters of abstract functions
- [x] Generate GF trees from the GF treebank

### Meeting
- We will continue work with the evaluation methods.
- The wordnet example-sentences:
    + Let Prasanth re-parse the sentences since spacy can be unreliable.
    + Group the sentences from wordnet together.
- GF gold-standard trees:
    + Generate variations at leaves and see how our model handles it.
- Assume independence when dealing with grand-parents.
- We need to address the problem with the parameter space increasing.
    + Dimension reduction
- We talked about how the model worked.
- We may continue with variational inference in the future.
- Prasanth will help us with pre-processing some UD-trees.




## Week 5
This week we will focus on analysing the current model and continuing working on calculating probabilities from GF trees. 

We were looking at the problem with evaluating our model, we found that wordnet has a list of example sentences for some synsets. We can use this sentences to evaluate that our bigram model chooses the right synset. 

We have also been working on the mathematical model we are using. We wanted to give our statistical model a more rigorous treatment. There is some difficulties translating what we are using the EM algorithm for into the common mathematical language. 

We have also tried out a trigram model but found that the parameter space grew so much that it was unfeasible to run any experiments now.

### Todo
- [x] Update the journal online
- [ ] Add resources to the bibliography
- [x] Generate a sequence of head-child pair from GF tree
- [x] Extend the model to use the grand parent
- [ ] Do a write-up of the current statistical model
- [x] Proof-of-concept variational inference
- [x] Run some experiments using the current model
    * [x] Find a data set for evaluation
    * [x] Estimate tree-probs on a few example sentences

### Points from the meeting
- We will use a more updated snapshot of the ud2gf repository
- Check out lib/src/Lang.labels 
- First order decomposition / second order decomposition
- Check LiLT gf2ud first part
- Look at libs/treebanks in GF for gold standard trees in GF

## Week 4
The focus this week has been at implementing tools for analysing the models from last week. We have also spent a few days on cleaning up the code since we now have a better understanding on how the model work.

- How is the model reacting when we add different languages -- check the KL-divergencies.
- How can we actually rank GF trees, how should the smoothing for out-of-vocabulary word look like?
- Use the UD tag in the EM algorithm.
- Check if there is a point to use parts from ud2gf.

## Week 3
We decided to start with trying the expectation maximisation (EM) algorithm. This is used in unsupervised learning to learn values of parameters that can't be observed. In order to understand the problem and to make a working prototype from which we can iterate. We have been reimplementing an experiment previously made by the group to get unigram and bigram probabilities. 

We can see that the algorithm can see the difference between word senses that intersect over different languages.