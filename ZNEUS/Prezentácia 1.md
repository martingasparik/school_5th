### Slide 1
#### Handling sensitive Data
Its irrelevant for our quest to feed our Model with personal data
#### Dropping attributes
well basically we dropped all the personal data and two medications `examide` `citoglipton` because their rows are all 0
#### Encoding
##### readmitted - target variable: 
1. Yes - 1
2. No - 0
##### medications: 
1. 'No': 0 
2. 'Steady': 1
3. 'Up': 2
4. 'Down': 3
#### Non-balanced Dataset → Underfitting
___
### Smote
Instead of randomly duplicating samples from the minority class (as simple oversampling does), **SMOTE** synthetically generates new samples by **interpolating** between existing samples of the minority class.

In short, the procedure is as follows:

- For each sample in the minority class, find its _k_ nearest neighbors (usually _k = 5_).
    
- Randomly select several of these neighbors.
    
- For each selected neighbor, create a new synthetic point that lies on the line segment between the original sample and its neighbor.
___
### Model
We decided to opt for ReLU, because we are working with simple numerical data (both the drug columns and readmitted use a simple encoding) and at the end we use a sigmoid to determine the binary classification. Adam and Cross Entropy were chosen after running the experiment a number of times. We also added a stopper function, which will stop the Neural Network after not being able to learn better, then in the last three epochs, making sure it stops before getting overfitted.