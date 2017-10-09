Objective:
❖ Supervised Learning: Build a sentiment analysis model to predict positive and negative

❖ Unsupervised Learning: Build a clustering model consisting of 2 clusters based on positive and negative reviews

❖ Divide the data into 4 clusters to enable finding more classes. Analyse each cluster and try to find the correct label for the new cluster. Repeat clustering until 4 new labels can be found, other than the original labels

Problem 1: Supervised Learning
1. Naïve Bayes Model: The Naive Bayes algorithm is based on conditional probabilities. It uses Bayes' Theorem, a formula that calculates a probability by counting the frequency of values and combinations of values in the historical data. Bayes' Theorem finds the probability of an event occurring given the probability of another event that has already occurred. If B represents the dependent event and A represents the prior event, Bayes' theorem can be stated as follows. Bayes' Theorem: Prob(B given A) = Prob(A and B)/Prob(A) To calculate the probability of B given A, the algorithm counts the number of cases where A and B occur together and divides it by the number of cases where A occurs alone.


**Confusion Matrix and Statistics **
pred_nb   negative  positive 
negative  2113      476 
positive  1012     2649 
Accuracy : 0.7619 
95% CI : (0.7512, 0.7724) 
No Information Rate : 0.5 P-Value [Acc > NIR] : < 2.2e-16


2. CTREE Model: Classification and Regression Trees or CART for short is a term introduced by Leo Breiman to refer to Decision Tree algorithms that can be used for classification or regression predictive modeling problems. Classically, this algorithm is referred to as “decision trees”, but on some platforms like R they are referred to by the more modern term CART. The CART algorithm provides a foundation for important algorithms like bagged decision trees, random forest and boosted decision trees.

Confusion Matrix and Statistics 
pred_ct  negative positive 
negative  2320    756 
positive  805     2369 
Accuracy : 0.7502 95% CI : (0.7393, 0.7609) 
No Information Rate : 0.5 P-Value [Acc > NIR] : <2e-16 Kappa : 0.5005 
Mcnemar's Test P-Value : 0.2244 Sensitivity : 0.7424 
Specificity : 0.7581 
Pos Pred Value : 0.7542 
Neg Pred Value : 0.7464 
Prevalence : 0.5000 
Detection Rate : 0.3712 
Detection Prevalence : 0.4922 
Balanced Accuracy : 0.7502 
'Positive' Class : negative

3. SVM Model: Support Vector Machines are based on the concept of decision planes that define decision boundaries. A decision plane is one that separates between a set of objects having different class memberships. A schematic example is shown in the illustration below. In this example, the objects belong either to class GREEN or RED. The separating line defines a boundary on the right side of which all objects are GREEN and to the left of which all objects are RED. Any new object (white circle) falling to the right is labeled, i.e., classified, as GREEN (or classified as RED should it fall to the left of the separating line).

**Confusion Matrix and Statistics** 
pred_svm negative positive 
negative 2435    492 
positive 690    2633 
Accuracy : 0.8109 
95% CI : (0.8009, 0.8205) 
No Information Rate : 0.5 P-Value [Acc > NIR] : < 2.2e-16 
Kappa : 0.6218 
Mcnemar's Test P-Value : 1.004e-08 
Sensitivity : 0.7792 
Specificity : 0.8426 
Pos Pred Value : 0.8319 
Neg Pred Value : 0.7924 
Prevalence : 0.5000 
Detection Rate : 0.3896 
Detection Prevalence : 0.4683 
Balanced Accuracy : 0.8109 
'Positive' Class : negative

4. Random Forest: Random forests or random decision forests are an ensemble learning method for classification, regression and other tasks, that operate by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees. Random decision forests correct for decision trees' habit of overfitting to their training set.

Confusion Matrix and Statistics
pred_rf negative positive
negative 2460    523 
positive 665    2602
Accuracy : 0.8099 
95% CI : (0.8, 0.8196) 
No Information Rate : 0.5 
P-Value [Acc > NIR] : < 2.2e-16

Kappa : 0.6198 
Mcnemar's Test P-Value : 4.298e-05 
Sensitivity : 0.7872 
Specificity : 0.8326 
Pos Pred Value : 0.8247 
Neg Pred Value : 0.7964 
Prevalence : 0.5000 
Detection Rate : 0.3936 
Detection Prevalence : 0.4773 
Balanced Accuracy : 0.8099 
'Positive' Class : negative