# Amazon SageMaker Python Notebook Examples

This repository contains a single Amazon SageMaker notebook demonstrating the execution of basic Python workloads using NumPy, PyTorch, and Pandas.

All code was executed inside Amazon SageMaker Unified Studio using the default managed notebook environment.

## Environment Details

Platform: Amazon SageMaker Unified Studio

Region: ap-south-1

Notebook Kernel: Python 3.11

Instance Type: Managed notebook (2 vCPU, 4 GB RAM)

Image: Default SageMaker Data Science image

No additional package installation was required.

## Notebook Overview

The notebook includes three independent sections:

Python with NumPy

Python with PyTorch

Python with Pandas

Each section is run in a separate cell and produces visible output inside the SageMaker notebook.

## NumPy

This section demonstrates basic numerical operations using NumPy.

What is covered:

Creating a NumPy array

Calculating mean and standard deviation

Performing vectorized arithmetic operations

Screenshot:
![NumPy](./numpy.png)


## PyTorch

This section demonstrates basic PyTorch usage inside SageMaker.

What is covered:

Creating tensors

Defining a simple neural network using torch.nn.Linear

Running a forward pass

Inspecting model weights and output tensors

Screenshot:

![PyTorch](./pytorch.png)

## Pandas

This section demonstrates basic data manipulation using Pandas.

What is covered:

Creating a DataFrame

Filtering rows based on conditions

Computing aggregate statistics

Screenshot:

![Pandas](./pandas.png)

## How This Was Run

SageMaker Unified Studio was opened from the AWS Console

A new notebook was created using the default Data Science image

Each code section was executed directly in the notebook

Outputs were verified in the notebook UI

Screenshots included above show the executed code and outputs inside SageMaker.