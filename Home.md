# Introduction

This is project to understand the Convolution Network.

It is coded with Python version 3.6.8 and tensorflow version 1.2.1

The different stages a clearly explained for helping the understang of the convolution network.

# Explanation

![3 layer convolution network](https://miro.medium.com/max/2048/1*1YGLNeWWyEsA9NpNK6Y0UA.jpeg)

This is an example of 3 layers convolution network, in our case, the following stage are implemented :
    CONV2D -> RELU -> MAXPOOL -> CONV2D -> RELU -> MAXPOOL -> FLATTEN -> FULLYCONNECTED

# Analysis

A small analysis is done of the epoch (loop of optimization), it is display in the sources. The best result is roughly 80% of accuracy, it can be explained due to the small number of data : 351 images (13 images of covid). 


# Implementation

You can use this algorithm for learning another binary problem
You have to modify :
1. The image file : imgpath="..\\images"
2. The positive test : positive = "covid" (string in the title of the image defining that match the problem)
3. Modify the size of the test/train data : "size_test = 10 # Size of images for testing"
