# Predicting Movie Ratings with Low-Rank Matrices
![Test error of every model we built](figures/hero.png)
**Low rank beats the averages once the baseline is subtracted. The chosen model (SVD) on our validation split at k=2 reaches 0.943 stars RSME, a 3% increase from the baseline's 0.973**
## The question
Can you predict what someone will like from what everyone else
likes? This may be possible, but there needs to be more people in the dataset, otherwise the predictions are going to be less accurate.
## The idea
Put the ratings in a matrix: one row per user, one column per
movie. 94% of it is empty. If tastes depend on a few hidden
factors, the full matrix should be close to low rank. We predict

3

the baseline (average + user effect + movie effect), then let the
SVD fill in the personal part with its best rank-k approximation.
We hid 10% of the ratings as a test set and never used them to
build any model.
## Results
1. **[Low rank beats averages, but only with the baseline
subtracted.]** Filling the gaps with movie averages before the SVD was worse than the baseline at every rank (best 0.993 stars). Taking the SVD of the baseline's misses beat the baseline at every rank, best 0.949 at k = 15 on validation.
![Test error against k](figures/rmse_vs_k.png)
2. **[What it learned.]** Without being told any genres, the SVD found hidden factors that separate dark, unusual films (A Clockwork Orange, Pulp Fiction) from crowd-pleasing blockbusters (Independence Day, Star Wars), and sci-fi/action films from musicals and family movies. Some factors, like the one separating forgettable 90s blockbusters from acclaimed classics, were harder to name.
## Limitations
- With 15 ratings, a new user gets almost the same crowd favorites as everyone else. For our example profile, the model moved no prediction by more than 0.16 stars, and its top 10 were all in the baseline's top 10.
- Every number comes from one random 10% split, so the exact values would shift with a different split.
- The factors are only as good as the ratings: the SVD finds whatever directions explain the most variation in who liked what, not necessarily human-readable genres.
## How to run it
Open any notebook in `notebooks/`, click "Open in Colab", then
Runtime -> Run all. Each notebook downloads the data itself.
Our functions are in `src/evaluate.py` and `src/models.py`.
## Data and references
- MovieLens 100K, GroupLens Research
(https://grouplens.org/datasets/movielens/100k/). Not included
here, as required by its license.
- F. M. Harper and J. A. Konstan (2015), The MovieLens Datasets:
History and Context, ACM TiiS 5(4).
- C. Eckart and G. Young (1936), The approximation of one matrix
by another of lower rank, Psychometrika 1, 211-218.
## Use of AI tools
used Claude to compile the repo into a more readable format in order to fill in findings without parsing the entire repository.
## About
Robert Albetel, Alex Santiago, Aiden Campbell, MATH 344L, University of South Carolina, Fall 2026.
