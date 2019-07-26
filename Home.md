# CLT
Central Limit Theorem: For a population with any distribution, the Sampling distribution of sample means approaches Normal distribution as the sample size increases.

# Support Vector Machine
* **Maximum Margin** classifier
* Binary linear classifier, non-probabilistic 
* can efficiently perform a non-linear classification using the kernel trick: implicitly mapping their inputs into high-dimensional feature spaces.
* Class Labels are **numeric** (+1 for positive class, -1 for negative class)
* hyper-parameters: soft margin c, kernel parameter gamma
* It's non-parametric (infinite parameters)
* Loss function: Hinge Loss
* Support vectors: 
  * datapoints/samples on the edge of the classifier boundary. they are most difficult to classify
  * only very small number of training samples can fully specify the decision function 
  * changing/removing support vector changes the boundaries
* Essentially everything related to the SVM depends on the simple dot products of the samples
* "maximization (finding widest road) will depend only on the dot product of pairs of support vector". So whether a new sample will be on the right or left of the road (decision boundary) depends on the dot product of the support vectors and the unknown sample 
* a constrained optimization problem (solved using Lagrange Multiplier method)
* Most **common library: LIBSVM**, which 
  * uses sparse vector format (omits inputs with 0 value)

* kernel trick intuition
  * the maximization depends only on the dot products of support vectors (learning decision boundary).
  * the decision rule also depends on the dot product of support vector and a new sample (making inference)
  * That means if we use a mapping function that maps our data into a higher dimensional space, then, the maximization and decision rule will depend on the dot products of the mapping function for different samples
* we just need to know K and not the mapping function itself. This function is known as Kernel function and it reduces the complexity of finding the mapping function. So, Kernel function defines inner product in the transformed space.
* Mercers theorem decide if a function can be kernel
* **Kernel functions** Types: (hyperparamter gamma)
  * Linear
  * Gaussian
  * RBF
  * Polynomial
  * Tanh
  * Sigmoid
* Works well with higher dimensional data (lots of features)
* Good for text classification using Linear Kernel: high accuracy with theoretical guarantees, works well with a large number of features/high dimension
* Linear Kernel is good enough for Text classification since most such data is linearly separable. Other kernels give similar results but are more complex. Preferred because simpler and faster)
* Liblinear implements linear svm using cordinate descent

[Nesta CMS](http://effectif.com/nesta "Nesta is a superb CMS")

# Multi-class Classification
Most algorithms are binary (logistic, svm)
* ## One vs All
** Class imbalance. Faster
* ## One vs One
** k(k-1)/2 classifiers. Majority vote. Computationally intensive. 

# Loss functions (Cost function)
depends on . prefer it to be continuous and differentiable (nice mathematical properties)
 gradient descent methods or stochastic gradient descent methods which rely on differentiability over the entire domain. Mean Absolute error and Hinge loss are not differentiable at 
## Regression Losses
### Mean Square Error/Quadratic Loss/L2 loss
square of the magnitude of difference. 
* outlier issues
### Mean Absolute Error/L1 loss
absolute differences between predictions and actual observations. more robust to outliers. Non-differentiable. needs more complicated tools such as linear programming to compute the gradients
## Classification Losses
### Hinge Loss/Multi class SVM Loss
* the score of correct category should be greater than sum of scores of all incorrect categories by some safety margin (usually one).
* y is either -1 or +1
* not differentiable at one point
* not differentiable, it’s a convex function which makes it easy to work with usual convex optimizers used in machine learning domain.
* requires quadratic programming
### Cross Entropy Loss/Negative Log Likelihood
 = -( ylog(y^) + (1-y)log(1-y^)
* log stands for logistic (1 / 1 + e^-f(x))
* y is 0 or 1. when actual label y==1, second half is 0. when actual label y==0, first half is 0
* most widely used for classification problem (especially in Neural Nets/Deep learning)
* penalizes heavily the predictions that are confident but wrong
* Mathematically, it is the preferred loss function under the inference framework of maximum likelihood. It is the loss function to be evaluated first and only changed if you have a good reason.
