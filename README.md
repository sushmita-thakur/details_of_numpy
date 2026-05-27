## 1. What is NumPy?

**NumPy**, which stands for **Numerical Python**, is an open-source Python library used for working with multi-dimensional arrays and matrices. It is the fundamental package for scientific computing in Python. 

In Data Science, whether you are dealing with tabular datasets, images (like computer vision projects), or model weights in Neural Networks, everything is internally represented as a NumPy array object called **`ndarray`**.

---

## 2. Why Use NumPy?

A common question is: *Why do we need NumPy arrays when Python already has built-in lists?* Here are the primary reasons why NumPy is heavily preferred in production-level Data Science pipelines:



* **Dynamic Typing vs Fixed Type:** Python lists hold objects of varying types, which requires overhead metadata for each element. NumPy arrays have a **fixed data type (homogeneous)**, optimizing CPU performance.
* **Contiguous Memory Allocation:** Python lists store references to objects scattered around memory locations. NumPy arrays are stored in a continuous block of memory, allowing lightning-fast data fetching.
* **Vectorization (No Loops Needed):** NumPy supports element-wise mathematical operations without writing slow Python `for` loops. It uses highly optimized C-libraries under the hood.

---

## 3. Core Functionalities & Code Snippets

Here are some essential functionalities of NumPy that are extensively used in cleaning data and feeding features to Machine Learning models:

### A. Creating Arrays
You can create 1D, 2D, or specific placeholder arrays easily.

```python
import numpy as np

# Creating a 1D and 2D Array
arr1d = np.array([1, 2, 3, 4])
arr2d = np.array([[1, 2, 3], [4, 5, 6]])

# Useful Placeholders
zeros_arr = np.zeros((3, 3))       # Creates a 3x3 matrix filled with 0s
range_arr = np.arange(0, 10, 2)    # Creates an array from 0 to 8 with a step of 2
identity  = np.eye(3)              # Creates a 3x3 Identity matrix