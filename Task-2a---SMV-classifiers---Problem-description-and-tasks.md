#### Pattern Recognition FS 2019 – Team "4.5 Biologists"  
### Task 2a - SVM (Support Vector Machine)
  
**Requirements:**
-	SVM-classification of complete MNIST test dataset with 2 different kernels (e.g. linear and RBF (Gaussian)
-	Parameter optimization
-	Cross-validation
-	Use of preexisting libraries is permitted (own implementation of methods is ****not**** required)
-	Code on Github
  
**Desired output:**
-	Accuracy during cross-validation
-	Optimized parameter values (e.g. C and gamma), also for kernels
-	Accuracy on test set
  
**Problem description and subtasks:**
1. &#9745; Detailed task description
2. &#9744; Develop multi-class SVM classifier for the MNIST training set  
	1. &#9744; Determination of separating hyperplanes (choose type)  
		* &#9744; One vs. One  
		* &#9744; One vs. All (with rejection)  
		* &#9744; One vs. All (without rejection) [*Potential advantage: Can be calculated, no estimation required*]
	2. &#9744; Maximization of margins  
	3. &#9744; Minimization of error  
	4. &#9744; Determination of support vectors (may be part of 2.i)
3.	&#9744; Kernelize SVM (implementation for two Kernels required):  
	1.	&#9744; linear  
	2.	&#9744; RBF (Gaussian)  
	3.	&#9744; polynomial  
	4.	&#9744; sigmoid  
4.	&#9744; Cross-validation (run all parameter combinations on training (sub)set) 
	1.	&#9744; Generation of multiple cross-validation data sets from full training sets  
	2.	&#9744; Optimization of kernel parameters  
	3.	&#9744; Output of accuracy during cross-validation  
	4.	&#9744; Record and output of optimized parameters  
5.	&#9744; Classification of MNIST test set  
6.	&#9744; Output of result summary (parameters, accuracy on test set)

**Resources:**
-     [https://scikit-learn.org/stable/modules/svm.html](https://scikit-learn.org/stable/modules/svm.html)