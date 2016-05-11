# Welcome to the **StackAI** wiki!
## Introduction

**StackAI** project intends to use machine learning approaches to find out patterns and make predictions on [StackExchange][0] dumped data. Our main goal is to apply deep neural networks techniques for predicting useful information for those who are creating, managing and answering questions on **StackExchange**. We also intend to create data visualization and find out interesting data patterns.

[0]: http://stackexchange.com/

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
will be using for our first version. Once everything works we plan to replace it by the awesome [GNeural Network][2].  

[1]: https://www.tensorflow.org/
[2]: https://www.gnu.org/software/gneuralnetwork
[4]: https://archive.org/details/stackexchange

**GNeural Network** is an interesting and efficient [GNU](www.gnu.org)
machine learning engine written in C++. To integrate it with our project
we will implement a new Python API for it. The profit on doing
so is that we'll be able to use all new features from **GNeural
Networks** and at the same time contribute to it.

### Algorithm approach

Our goal is to use a deep neural network approach implemented with a SVM on the last label (seeking an accurate result) and use [Stack Exchange dumped data][4] for training it . This data set contains all data from all Stack Exchange apps, such as [Stack Overflow][5] and [Unix & Linux][6], on a 36GB of compressed XML files with all users' confidential data removed, such as name, address, telephone number, etc...

The training will be implemented using **Genetic Algorithms** for finding a good region for using the **Descent Gradient algorithm**. It will avoid the Gradient Descent algorithm to converge to a local minimum.

[5]: http://stackoverflow.com/
[6]: http://unix.stackexchange.com/

After that, a nice user interface will allow any user to manage its questions, comments and answers warning him if a message will probably be deleted, when it will be answered, and many others patterns that we find out on the data set. To make this feature possible, it's necessary feeding the trained deep neural network with the new data, so a crawler will be also developed.

The crawler will allow us to use a [**Reinforcement Learning**][7] approach. It will allow the deep neural network to improve itself based on the new content added to the Stack Exchange apps and will make possible the AI algorithm reach the global optimum.

[7]: http://reinforcementlearning.ai-depot.com/

### Data Management

We have built an app using the [Django micro-framework][3] for loading all [dumped data from
Stack Exchange][4] on a database. It will also allow us to provide a nice interface
to manage it and display the output of the algorithm. It will also allow us to change the data base manager when 
we think it's necessary and it will be also a contribution to the awesome 
Django community, as we will implement this as an re-usable [Django app][8].

[3]: https://www.djangoproject.com/
[8]: https://docs.djangoproject.com/en/1.9/intro/reusable-apps/

### Testing Tools

In order to test our predictions we'll need fresh data from **StackExchange**,
to do so we'll extract some with [Scrapy](http://scrapy.org/) and use it
as testing samples.









