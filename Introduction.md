The IMDb dataset contains 25,000 highly polar movie reviews for training and 25,000 for testing. The labelled dataset contains positive and negative reviews (Binary Classification) to train the sentiment analysis model and predict the outcome for unseen/test data. There are additional 25,000 unlabelled data to be used for Unsupervised Machine Learning and cluster them into positive and negative reviews.

**Problem Statement**
Based on the above dataset, there is an interesting problem for all the movie buffs. The IMDb dataset containing labelled and unlabelled reviews of movies. Here, I need to classify the reviews into positive and negative sentiments thus classifying the movies having the most good reviews. I need to also try to find out the keywords in reviews which are defining the overall reviews of the movie. This will help in knowing the movies or genre of movies performing best and later on one can check out those movies if one has not already. This project will help me explore the people perspective on different movies.
Data Description
Dataset contains movie reviews along with their associated binary sentiment polarity labels. The dataset is downloaded from Stanford Education website, ACL 2011 paper.

@InProceedings{maas-EtAl:2011:ACL-HLT2011,
author = {Maas, Andrew L. and Daly, Raymond E. and Pham, Peter T. and Huang, Dan and Ng, Andrew Y. and Potts, Christopher},
title = {Learning Word Vectors for Sentiment Analysis},
booktitle = {Proceedings of the 49th Annual Meeting of the Association for Computational Linguistics: Human Language Technologies},
month = {June},
year = {2011},
address = {Portland, Oregon, USA},
publisher = {Association for Computational Linguistics},
pages = {142--150},
url = {http://www.aclweb.org/anthology/P11-1015}
}
The paper Learning Word Vectors for Sentiment Analysis By Andew L. Mass, et al., has been referenced as a guide to complete this project, which is considered as the milestone for all text mining project.

The following key points are extracted from the dataset.
❖ Total number of reviews == 50,000
❖ Train set == 25,000 (12,500 pos + 12,500 neg)
❖ Test set == 25,000 (12,500 pos + 12,500 neg)
❖ Unlabelled documents for unsupervised learning == 50,000
❖ Max review for a given movie <= 30
❖ Negative review <= 4 (labelled dataset)
❖ Positive review >= 7 (labelled dataset)
❖ Unsupervised dataset, even number of reviews > 5 and <= 5
❖ Number of top level directories are 2, [train/, test/]
❖ Both contain [pos/, neg/] directories for review with binary levels positive and negative
❖ Reviews are stored in text [[id]_[rating].txt] where [id] is a unique id and [rating] is the star rating for that review on a 1-10 scale.
❖ The [train/unsup/] directory has 0 for all ratings
❖ IMDb URLs for each review is stored in a separate [urls_[pos, neg, unsup].txt] file.
❖ Already-tokenized bag of words (BoW) features stored in .feat files in the train/test directories. The feature indices in these files start from 0, and the text tokens corresponding to a feature index is found in [imdb.vocab]. So a line with 0:7 in a .feat file means the first word in [imdb.vocab] (the) appears 7 times in that review.
❖ [imdbEr.txt] - Expected rating for each token in [imdb.vocab].
❖ .feat files: These files are in LIBSVM format, an ascii sparse-vector format for labelled data. The interface and extension to use these file types in R is referenced from http://www.csie.ntu.edu.tw/~cjlin/libsvm/ which asks to use package “e1071”.

**Project Approach**
The entire project has been divided into five phases with Active Learning as the culmination step for this project. The six phases of project is based on Data Analytics Lifecycle principles of Discovery, Data Preparation, Model Planning, Model Building, Results Communications and Operationalization.
I have basically approached my project in the following phases:

Phase 1: Data Reading, Cleaning and Stemming, and Feature Selection
❖ Read the labelled data from respective folders, store in data-frames with suitable structure
❖ Clean the data
❖ Remove stop words from the data
❖ Apply Stemming and Lemmatization
❖ Apply feature selection to select most important words/features and drop others

Phase 2: Data Exploration
❖ Extraction of most common words associated with each category (positive & negative)
❖ Extraction of the lowest frequency and highest frequency words
❖ Classification of each words along with its frequency with the review it is connected to
❖ Read unlabelled data from respective folder and store in suitable data frame structure
❖ Creation of a cluster to separate positive and negative words using k-means algorithm

Phase 3: Data Visualization
❖ Creation of a word cloud with positive and negative words after cleansing
❖ Visualisation of the positive and negative words distribution
❖ Visualisation of movies with the high-frequency keywords
❖ Visualisation of most important features

Phase 4: Model Building and Evaluation
❖ Supervised Learning: Build a sentiment analysis model to predict positive and negative classes
❖ Unsupervised Learning: Build a clustering model consisting of 2 clusters based on positive and negative reviews
❖ Supervised Learning: Compare the performance of different machine learning models, at least 2
❖ Unsupervised Learning: Compare the performance of different models, at least 2
❖ Divide the data into 4 clusters to enable finding more classes. Analyse each cluster and try to find the correct label for the new cluster. Repeat clustering until 4 new labels can be found, other than the original labels (positive and negative)