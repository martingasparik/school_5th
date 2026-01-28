**Day**: 07-10-2025

**SUBJECT**: #ZNEUS 

**Tags**: #ML #Classification #Regression
## References
[[03__ZNEUS_-_Intro_(IH).pdf]]
___
## NN Introduction
- 1956 - founded
## ML (subfield of AI)
	- Learn from data
- Paradigms in ML
	- Supervised Learning
	- unsupervised Learning
	- Reinforcement Learning
### Classification
- Predicting Labels
- Logistic Regression; Decision Trees; Random Forest; SVM; Clustering; NN
### Regression
- Regression is a statistical method used to model and analyze the relationship between a dependent variable and one or more independent variables.
- Linear Regression; Decision Trees...
## Representation Learning
- Transformation
### Feature Engineering
- cannot work with raw data
- creating, transforming, selecting...
- provides inputs that capture patterns
#### Workflow
1. Data Collection
2. Preprocessing
3. Feature Extraction
4. Feature Selection
5. Training Model
6. Model Evaluation and Iteration
## Deep Learning
- deeper layers  are more abstract features
#### Single-Layer Perceptron
Multiple Parallel perceptrons
#### Multi-Layer Perceptron
Sequence of single-layer perceptrons that can learn complex patterns
non-linear activations between successive SLP
## Activation Functions
### Sigmoid
σ (z) = 1/1+e^-Z
σ' (z) = σ (z)(1- σ(z))
#### ReLu
Rectified Linear Units
ReLU(z) = max(0,z)
ReLU'(z) = 1 if z > 0; else 0
#### Leaky ReLu
α = 0,1
lReLU(z) = max(αz,z)
lReLU'(z) = 1 if z>0 else α 
#### tanH
tahn(z) = (e^z - e^-z)/ (e^z + e^-z)
tahn'(z) = 1 - tahn^2(z)

Better gradient propagation than SigM
___
## Learning representations by back-propagating errors
## Training by Back-Propagation
### Gradient Descent & Learning Rate
- f(x) = x^2
- **Gradient** - indicates the direction of the biggest positive number

### Linear Regression
y = w1\*x + w0
- separates the feature space using a line or a hyper-plane
### Linear Classification
### Loss Function
- measures, how good does the function estimate y for the given sample x
### Cost Function
- Measures, how good does the function estimate y for the entire data set
### Training the Model
- to train the model we need to minimize the function J(θ)

- start at random point
- Actualize weights
	- with the goal to minimize J(θ)
### Loss Functions
- L1 LOSS - Absolute error
- L2 LOSS - Square error
- Huber Loss - Combines L1 & L2
### Cost Functions - Mean Error
- Mean Square Error
___
### Architectures
- ***Feedforwards Neural Networks - FNN***
	- The simplest type
	- one direction data flow
	- MLP
	- basic classification, regression
- ***Convolutional Neural Networks - CNN***
	- images
	- image cassification, object detection, facial recognition
	- example: ResNet, VGG
- ***Recurrent Neural Networks - RNN***
	- maintaining memory of inpts through loops
	- certain variants address vanishing gradient issues
	- time-series prediction, natural language processing
	- example: LSTM, GRU
- ***Transformer Architectures***
	- attention mechanisms
		- the importance of different parts of input data
		- excelling in parallel processing of sequences
		- handles long-range dependecies in data
	- mechine translations, chatbots
	- vision tasks (transformers)
	- example: BERT, GPT, Vit
- ***Generative Adversarial Networks - GAN***
	- consist of 2 networks
	-  Generator and discriminator - trained adversarially to generate realistic data
	- image generation, data augmentation, style transfer
	- example: DCGAN StyleGAN
- ***Autoencoders***
	- Comprise 2 NN
		- Ecoder that compresses input into latent representation
		- Decoder that reconstructs the input
	- dimensionality reduction, denoising, anomaly detection
	- Variational Autoencouders - VAE
- ***Graph Neural Networks - GNN***
	- relationships between nodes and edges
	- Social network analysis, molecular chemistry, recommendation systems
	- example: Graph Convolutaional Network - GCN
