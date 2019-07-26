
# Support Vector Machine
* **Maximum Margin** classifier
* Binary linear classifier, non-probabilistic 
* Class Labels are **numeric** (+1 for positive class, -1 for negative class)
* hyper-parameter c
* Loss function: Hinge Loss
* Support vectors: 
  * datapoints/samples on the edge of the classifier boundary. they are most difficult to classify
  * only very small number of training samples can fully specify the decision function 
  * changing/removing support vector changes the boundaries
* Essentially everything related to the SVM depends on the simple dot products of the samples
* "maximization (finding widest road) will depend only on the dot product of pairs of support vector". So whether a new sample will be on the right or left of the road (decision voundary) depends on the dot product of the support vectors and the unknown sample 
* a constrained optimization problem (solved using Lagrange Multiplier method)
* Most **common library: LIBSVM**, which 
  * uses sparse vector format (omits inputs with 0 value)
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
* not differentiable at one point
* requires quadratic programming
### Cross Entropy Loss/Negative Log Likelihood
 = -( ylog(y^) + (1-y)log(1-y^)
* log stands for logistic (1 / 1 + e^-f(x))
* when actual label y==1, second half is 0. when actual label y==0, first half is 0
* most widely used for classification problem (especially in Neural Nets/Deep learning)
* penalizes heavily the predictions that are confident but wrong
* 