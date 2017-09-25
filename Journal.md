# Journal

## Week 5
- How can we get UD output from GF?
- What examples sentences can we test?

## Week 4
The focus this week has been at implementing tools for analysing the models from last week. We have also spent a few days on cleaning up the code since we now have a better understanding on how the model work

- How is the model reacting when we add different languages -- check the KL-divergencies.
- How can we actually rank GF trees, how should the smoothing for out-of-vocabulary word look like?
- 

## Week 3
We decided to start with trying the expectation maximisation (EM) algorithm. This is used in unsupervised learning to learn values of parameters that can't be observed. In order to understand the problem and to make a working prototype from which we can iterate. We have been reimplementing an experiment previously made by the group to get unigram and bigram probabilities. 

We can see that the algorithm can see the difference between word senses that intersect over different languages.