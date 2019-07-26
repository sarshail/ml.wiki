
# Support Vector Machine
* **Maximum Margin** classifier
* Binary classifier
* Class Labels are **numeric** (+1 for positive class, -1 for negative class)
* hyper-parameter c
* Support vectors: 
  * datapoints/samples on the edge of the classifier boundary. they are most difficult to classify
  * only very small number of training samples can fully specify the decision function 
  * changing/removing support vector changes the boundaries
    * tets
* "maximization will depend only on the dot product of pairs of support vector". So whether a new sample will be on the right or left of the road (decision voundary) depends on the dot product of the support vectors and the unknown sample 
* Essentially everything related to the SVM depends on the simple dot products of the samples
* Most common library: LIBSVM, which 
  * uses sparse vector format (omits inputs with 0 value)
* Kernel functions Types: (hyperparamter gamma)
  * Linear
  * Gaussian
  * RBF
  * Polynomial
  * Tanh
  * Sigmoid
* Works well with higher dimensional data (lots of features)
* Good for text classification using Linear Kernel: high accuracy with theoretical guarantees, works well with a large number of features/high dimension
* Linear Kernel is good enough for Text classification since most such data is linearly separable. Other kernels give similar results but are more complex. Preferred because simpler and faster)

# Multi-class Classification
Most algorithms are binary (logistic, svm)
* ## One vs All
** Class imbalance. Faster
* ## One vs One
** k(k-1)/2 classifiers. Majority vote. Computationally intensive. 

