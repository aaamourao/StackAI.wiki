# Welcome to the **StackAI** wiki!
## Introduction

**StackAI** project intends to use machine learning approaches to find out patterns and make predictions on **StackExchange** dumped data. Our main goal is to apply deep neural networks techniques for predicting useful information for those who are creating, managing and answering questions on **StackExchange**. We also intend to create data visualization and find out interesting data patterns.

## Goals

So far, the goals for v1.0.0 are:

* Predict how many up/down votes a question is going to get after a given time interval
* Predict when a question is going to be answered
* Predict if a post is going to be blocked or removed
* Predict the expected amount of answers for a given question

## Metodology & Tools

This project is implemented using mainly Python libraries and frameworks. Python was chosen for its simplicity and for the great amount of
tools already available to work with machine learning tasks.

### Machine Learning Engine

[TensorFlow][1] is a reliable and well known machine learning library that we
will be using for our first version. Once everything works we plan to integrate StackAI with the awesome [GNeural Network][2] project replacing TensorFlow.

[1]: "https://www.tensorflow.org/"
[2]: "https://www.gnu.org/software/gneuralnetwork"

**GNeural Network** is an interesting and efficient [GNU](www.gnu.org)
machine learning engine written in C++. To integrate it with our project
we will implement a new Python API for it. The profit on doing this
integration is that we'll be able to use all new features from **GNeural
Networks** and at the same time contribute to it.

### Data Management

We have built a Django interface to receive all dumped data from
[StackExchange][3], add it to a database and provide a nice interface
to manage it.

[3]: "http://stackexchange.com/"

### Testing Tools

In order to test our predictions we'll need fresh data from **StackExchange**,
to do so we'll extract some data with [Scrapy](http://scrapy.org/) and use it
as testing samples.









