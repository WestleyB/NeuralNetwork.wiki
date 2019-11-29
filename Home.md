Welcome to the NeuralNetwork wiki!

Some notes for the pitch.

## Introduction

Thank you all for coming to this present that will be focus on the convolutional neural networks.
You all already see this kind of pictures with the highlight of some objects, persons or animals.
Each object identified is the result of a classification performed by a neural network trained to identify this different type of objects.

A Convolutional Neural Network (ConvNet/CNN) is a Deep Learning algorithm which can take in an input image, assign importance (learnable weights and biases) to various aspects/objects in the image and be able to differentiate one from the other. 

## Neural Network

Before dive into the CNN, you may need a recall about what is a neural network.
A Neural Network is an algorithm that operates similarly to the human brain.
Imagine a neural network as a black box that takes inputs like pictures and give an output as such as a class.

The neural network itself has many small units called neurons, these neurons are grouped into several layers. 
Layers are columns of neurons that are connected to each other through their neurons.

A neurone receives an input from some other units, or perhaps from an external source. Each input has an associated weight w, which can be modified so as to model synaptic learning. The unit have a bias b and computes some function f of the weighted sum of its inputs

The process by which a Neural Network learns is called the Backpropagation algorithm.
This simple terms, BackProp is like “learning from mistakes“

We calculate the total error at the output nodes and propagate these errors back through the network using Backpropagation to calculate the gradients.

- The real challenge is finding the right weights (neuron value) in order to compute the correct results. 
- When the result is not correct the network is able to go back thought a mechanism known as a back-propagation to update his parameters (biases and weights)

## Intuition and basic architecture

Let's move on with some intuition and the basic architecture of CNN.
When you want to work with a picture, you have to keep in mind that the size is very important.
A picture with colour is nothing than a matrix of pixels values with 3 colour channels, 
so our picture is more than 6 million inputs features.
If we use a classical fully connected neural network, we will need neural network with huge amount of neurons, that mean we will have 6 million time the number of parameters of the network.
	- So the full connectivity is very costly
	- The huge number of parameters could lead to overfitting (the algorithm learn to much the training picture and will be less efficient on new picture)
	- And we looking for translational invariancethe order of parameters are important for a picture

## Intuition and basic architecture

Left: A ConvNet arranges its neurons in three dimensions (width, height, depth), as visualized in one of the layers. 
Every layer of a ConvNet transforms the 3D input volume to a 3D output volume of neuron activations. 
In this example, the red input layer holds the image, so its width and height would be the dimensions of the image, and the depth would be 3 (Red, Green, Blue channels).
