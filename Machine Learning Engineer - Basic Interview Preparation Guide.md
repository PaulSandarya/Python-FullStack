# Machine Learning Engineer - Basic Interview Preparation Guide

This guide covers the role, essential technical fundamentals, practical interview questions, scenario-based questions and a simple evaluation approach. It does not include coding exercises or a week-wise study plan.

## 1. Understanding the Role

A Machine Learning Engineer builds, trains, evaluates and deploys models that learn from data. The candidate should understand the complete flow from raw data to a working model in production, including data preparation, model selection, evaluation and monitoring.

| Area | What the candidate should know |
| --- | --- |
| Programming | Python, NumPy, Pandas and basic SQL |
| Mathematics | Statistics, probability, linear algebra and basic calculus |
| Core Machine Learning | Supervised and unsupervised learning, common algorithms |
| Model Evaluation | Metrics, cross validation, overfitting and underfitting |
| Libraries and Frameworks | Scikit-learn, and TensorFlow or PyTorch |
| Deep Learning | Neural networks, CNN, RNN and basics of transformers |
| Deployment | REST APIs, Docker, model serving and cloud basics |
| Practices | Git, experiment tracking, data privacy and responsible use of data |

## 2. Basic Technical Questions and Answers

### Python and Data Handling

**Q1. Why is Python popular for machine learning?**

Python is simple to read and has a strong ecosystem of libraries such as NumPy, Pandas, Scikit-learn, TensorFlow and PyTorch, which cover data handling, modelling and deployment.

**Q2. What is the difference between NumPy and Pandas?**

NumPy provides fast multi-dimensional arrays and numerical operations. Pandas is built on top of it and provides labelled tabular structures, called Series and DataFrames, for cleaning and analysing data.

**Q3. What is the difference between a list and a NumPy array?**

A list can hold mixed data types and is slower for numerical work. A NumPy array holds a single data type and supports fast vectorised operations.

**Q4. How do you handle missing values?**

The options include removing rows or columns, filling with the mean, median or mode, using forward or backward fill for time series, or using a model-based imputation. The choice depends on how much data is missing and why it is missing.

### Statistics and Mathematics

**Q5. What is the difference between mean, median and mode?**

The mean is the average, the median is the middle value and the mode is the most frequent value. The median is preferred when the data has outliers.

**Q6. What are variance and standard deviation?**

Variance measures how far values are spread from the mean. Standard deviation is the square root of variance and is expressed in the same unit as the data.

**Q7. What is a normal distribution?**

It is a symmetric, bell-shaped distribution where most values lie close to the mean. About 68 percent of values fall within one standard deviation of the mean.

**Q8. What is correlation, and does it imply causation?**

Correlation measures how strongly two variables move together. It does not prove that one causes the other, because a third factor may influence both.

**Q9. What is a p-value?**

A p-value is the probability of seeing a result at least as extreme as the observed one, assuming the null hypothesis is true. A small value suggests the result is unlikely to be due to chance alone.

### Machine Learning Fundamentals

**Q10. What is machine learning?**

Machine learning is a method where a system learns patterns from data and uses them to make predictions or decisions without being explicitly programmed for each case.

**Q11. What is the difference between supervised, unsupervised and reinforcement learning?**

Supervised learning uses labelled data to predict outcomes. Unsupervised learning finds structure in unlabelled data, such as clusters. Reinforcement learning trains an agent to take actions that maximise a reward.

**Q12. What is the difference between classification and regression?**

Classification predicts a category, such as spam or not spam. Regression predicts a continuous number, such as a house price.

**Q13. What is overfitting and how can it be reduced?**

Overfitting happens when a model learns the training data too closely, including noise, and performs poorly on new data. It can be reduced with more data, simpler models, regularisation, dropout, early stopping and cross validation.

**Q14. What is underfitting?**

Underfitting happens when a model is too simple to capture the pattern in the data, so it performs poorly on both training and test data.

**Q15. What is the bias-variance tradeoff?**

Bias is error from overly simple assumptions. Variance is error from sensitivity to small changes in training data. Reducing one often increases the other, so the goal is a balance that generalises well.

**Q16. Why do we split data into training, validation and test sets?**

The training set is used to fit the model, the validation set to tune it, and the test set to give an unbiased final estimate of performance on unseen data.

**Q17. What is cross validation?**

Cross validation divides the data into several folds, trains on some and validates on the remaining one, and repeats this so every fold is used for validation. It gives a more reliable performance estimate.

### Algorithms

**Q18. How does linear regression work?**

It fits a straight line, or a hyperplane for several features, that minimises the sum of squared differences between predicted and actual values.

**Q19. How does logistic regression work?**

It applies a sigmoid function to a linear combination of features to output a probability between 0 and 1, which is then converted into a class using a threshold.

**Q20. How does a decision tree work?**

It splits the data repeatedly on feature values that best separate the target, using measures such as Gini impurity or entropy, until it reaches leaf nodes that give the prediction.

**Q21. What is the difference between bagging and boosting?**

Bagging trains many models independently on random samples and averages them, as in Random Forest. Boosting trains models one after another, with each new model correcting the errors of the previous one, as in Gradient Boosting and XGBoost.

**Q22. How does K-Nearest Neighbours work?**

It predicts the output for a new point based on the majority class or average value of its K closest points in the training data.

**Q23. How does K-Means clustering work?**

It places K centroids, assigns each point to the nearest centroid, recalculates the centroids and repeats until the assignments stop changing.

**Q24. What is Principal Component Analysis?**

PCA reduces the number of features by projecting data onto new axes that capture the maximum variance, while keeping as much information as possible.

### Model Evaluation

**Q25. What is a confusion matrix?**

It is a table that compares predicted and actual classes, showing true positives, true negatives, false positives and false negatives.

**Q26. What are precision, recall and F1 score?**

Precision is the share of predicted positives that are correct. Recall is the share of actual positives that were found. The F1 score is the harmonic mean of the two.

**Q27. Why is accuracy not always a good metric?**

On imbalanced data, a model that always predicts the majority class can show high accuracy while being useless. Precision, recall, F1 and AUC give a better picture.

**Q28. What is ROC-AUC?**

The ROC curve plots the true positive rate against the false positive rate at different thresholds. AUC is the area under that curve and shows how well the model separates the classes.

**Q29. Which metrics are used for regression?**

Common metrics are Mean Absolute Error, Mean Squared Error, Root Mean Squared Error and R-squared.

### Data Preprocessing and Feature Engineering

**Q30. What is feature scaling and why is it needed?**

Scaling puts features on a similar range, using normalisation or standardisation. It is important for distance-based and gradient-based models such as KNN, SVM and neural networks.

**Q31. How do you handle categorical variables?**

Use label encoding for ordered categories and one-hot encoding for unordered categories. For very high-cardinality features, target encoding or embeddings may be used.

**Q32. How do you handle imbalanced data?**

Options include resampling, such as oversampling the minority class or undersampling the majority class, using class weights, using techniques such as SMOTE, and choosing suitable metrics.

**Q33. What is data leakage?**

Data leakage happens when information from outside the training data, such as test data or future values, is used while building the model. It makes results look better than they will be in production.

**Q34. What is regularisation?**

Regularisation adds a penalty on large model weights to prevent overfitting. L1 can shrink some weights to zero, which also performs feature selection, while L2 shrinks weights smoothly.

### Deep Learning

**Q35. What is a neural network?**

It is a set of connected layers of nodes, where each node applies weights and an activation function to its inputs, allowing the network to learn complex patterns.

**Q36. What is an activation function?**

It introduces non-linearity into the network. Common examples are ReLU, sigmoid, tanh and softmax.

**Q37. What are gradient descent and backpropagation?**

Backpropagation calculates how much each weight contributed to the error. Gradient descent then updates the weights in the direction that reduces that error.

**Q38. What is the vanishing gradient problem?**

In deep networks, gradients can become extremely small as they move backward through layers, so early layers learn very slowly. ReLU, careful initialisation and residual connections help reduce it.

**Q39. Where are CNNs and RNNs used?**

Convolutional Neural Networks are mainly used for images. Recurrent Neural Networks and their variants, LSTM and GRU, are used for sequences such as text and time series.

**Q40. What is a transformer?**

A transformer is an architecture that uses attention to weigh the importance of different parts of the input. It is the basis of modern language models.

**Q41. What is transfer learning?**

It means reusing a model trained on a large dataset as a starting point for a new, related task, which reduces the data and training time required.

### Deployment and Practices

**Q42. How is a trained model deployed?**

The model is saved, wrapped in a REST API using a framework such as Flask or FastAPI, packaged with Docker and hosted on a server or cloud service so that applications can request predictions.

**Q43. What is model drift?**

Drift occurs when the data or the relationship between inputs and outputs changes over time, causing model performance to degrade. It is handled through monitoring and retraining.

**Q44. Why is experiment tracking and version control important?**

They make results reproducible by recording code, data versions, parameters and metrics for every run, so the team can compare experiments and roll back when needed.

## 3. Basic Scenario-Based Technical Questions

| Interview question | What a good answer should cover |
| --- | --- |
| The model has 99 percent accuracy but performs badly in production. What would you check? | Data leakage, class imbalance, differences between training and live data, wrong metric choice. |
| How would you build a model to predict employee attrition? | Problem definition, data collection, cleaning, feature engineering, baseline model, evaluation with suitable metrics, fairness and privacy. |
| Training accuracy is high but test accuracy is low. What would you do? | Identify overfitting, apply regularisation, simplify the model, gather more data, use cross validation. |
| The dataset has many missing values. How would you proceed? | Understand the cause, measure the extent, choose deletion or imputation, and compare the effect on the model. |
| The positive class is only 2 percent of the data. How do you handle it? | Resampling, class weights, precision, recall and F1, threshold tuning. |
| How would you choose between two models? | Evaluation metrics, cross validation, complexity, training time, interpretability and business need. |
| How would you deploy a model and keep it reliable? | API serving, containerisation, logging, monitoring, drift detection and retraining plan. |
| How would you protect sensitive personal data used for training? | Anonymisation, access control, encryption, consent and compliance with data privacy rules. |
| How would you explain a model's decision to a non-technical stakeholder? | Simple language, feature importance, examples, and the limits of the model. |

## 4. Steps to Follow During the Technical Interview

**Understand the candidate's experience**

Ask about total experience, previous companies, projects handled and individual responsibilities.

**Evaluate programming and data handling**

Check Python, NumPy, Pandas, data cleaning and basic SQL.

**Evaluate mathematics and statistics**

Check probability, distributions, hypothesis testing, correlation and the intuition behind common algorithms.

**Evaluate machine learning fundamentals**

Check supervised and unsupervised learning, overfitting, bias and variance, and the common algorithms.

**Evaluate model evaluation skills**

Check metric selection, confusion matrix, cross validation and handling of imbalanced data.

**Evaluate deep learning knowledge**

Check neural network basics, activation functions, CNN, RNN and transfer learning, based on the role requirement.

**Check deployment awareness**

Check APIs, Docker, cloud basics, monitoring and version control.

**Ask project-based questions**

Understand the candidate's actual contribution, the data used, challenges faced, how results were measured and how the model was used in practice.

**Check communication and problem-solving**

Evaluate whether the candidate can explain technical concepts clearly and approach problems logically.

## 5. What to Take Care of While Evaluating Candidates

- Do not evaluate candidates only on theoretical definitions.
- Ask them to explain concepts using examples from their actual projects.
- Check whether they understand the complete flow from data collection to deployment.
- Differentiate between hands-on experience and knowledge gained only from courses.
- Check whether they choose metrics based on the business problem and not by habit.
- Check whether they are aware of data leakage, bias and overfitting.
- Check whether they can independently troubleshoot poor model performance.
- Check awareness of data privacy and fair use of data, especially for employee or customer data.
- If they do not know a particular algorithm or tool, assess their fundamentals and ability to learn.

## 6. Candidate Evaluation Format

| Evaluation parameter | What to assess |
| --- | --- |
| Programming | Python, NumPy, Pandas and SQL |
| Mathematics and statistics | Probability, distributions and hypothesis testing |
| Machine learning concepts | Algorithms, overfitting and feature engineering |
| Model evaluation | Metrics, validation and imbalanced data |
| Deep learning | Neural networks, CNN, RNN and transformers |
| Deployment | APIs, Docker, cloud and monitoring |
| Project knowledge | Real project experience and personal contribution |
| Communication | Technical explanation |
| Problem-solving | Debugging and logical thinking |
