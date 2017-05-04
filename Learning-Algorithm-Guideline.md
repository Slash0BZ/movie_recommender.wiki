## Learning Algorithm Guideline

We used a dataset from [MovieLens](https://movielens.org), which contains about 27,000 movies. Each movies is associated with a 1128 long tag vector, which represents the "features" of a movie. We used this vector as the main feature vector of a movie, combining with Genres to achieve the final feature vector.

We used this method to produce the feature vector since this is the most applicable way to construct our learning structure. Using a consistent feature vector enables us to generate predictions based on the dataset we have, without being too overdemanding. 

For the learning algorithm, we used Support Vector Machine to predict a binary label (above-average-rating/below-average-rating) for each movie. The definition of the label is if a movie is rated a score above the specific user’s average score, then it is above-average-rating, vice versa. The average rating changes dynamically every time a user adds a movie, so we train the model every time.

The reason we picked SVM is because it performed the best. In `mrelearner/train/mrlib.py` we implemented several test learner and tested the learners on the real world user ratings that MovieLens dataset provides, SVM achieved the best result for correctly predicting the binary label.