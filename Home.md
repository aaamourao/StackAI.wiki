# Welcome to the **StackAI** wiki!
## Introduction

**StackAI** project intends to use machine learning approaches to find out patterns and make predictions on **StackExchange** dumped data. Our main goal is to apply deep neural networks techniques for predicting useful information for those who are creating, managing and answering questions on **StackExchange**. We also intend to create data visualization and find out interesting data patterns.

The machine learning engine will be firstly implemented using [TensorFlow](https://www.tensorflow.org/) as a proof of concept. Later, the awesome [GNeural Network](https://www.gnu.org/software/gneuralnetwork/) will take its place as our **AI engine**. So we intend and encourage people to contribute to this [GNU](www.gnu.org) project.

So far, the goals for v1.0.0 are: 

* Predict how many up/down votes a question is going to get after a given time interval
* Predict when a question is going to be answered
* Predict if a post is going to be blocked or removed


## User installation

Under development...

## Dev setup

First, check if you have *mysql* and *virtualenv* installed on your computer.

Clone our repo:

```
    git clone https://github.com/aaamourao/StackAI.git
```

Create a virtual enviroment:

```
    cd StackAI
    virtualenv --distribute venv
```

Install python requirements:

```
   pip install requirements.txt
``` 
## Project road map: changelog

### Current version: 0.0.1

### Features under development