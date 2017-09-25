# Journal

## Week 5
This week we will focus on analysing the current model and continuing working on calculating probabilities from GF trees. 

### Todo
- [x] Update the journal online
- [ ] Add some resources to the bibliography
- [ ] Generate a sequence of head-child pair from GF tree
- [ ] Extend the model to use the grand parent
- [ ] Do a write-up of the current statistical model
- [ ] Run some experiments using the current model
    * [ ] Investigate KL-divergencies
    * [ ] Estimate tree-probs on a few example sentences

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