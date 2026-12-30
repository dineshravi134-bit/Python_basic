# Python Basic: Data Structures – Strings & Tuples

This repository contains solutions for **Python Basic**, focusing on foundational Python data structures: **Strings** (concatenation, indexing, slicing, and built-in methods) and **Tuples** (creation, concatenation, repetition, and slicing).

## 📋 Assignment Overview

The assignment is implemented in a Jupyter / Google Colab notebook and covers two core sections:

### 1. Strings (Concatenation, Slicing & Methods)

* **String Concatenation:**

  * Takes user input for a name and concatenates it with `"Hello! "`.

  * Appends `", Welcome to Python Programming"` to form the complete greeting message.

* **String Indexing & Slicing:**

  * Prints the first character (`greet[0]`) and last character (`greet[-1]`).

  * Extracts the first 5 characters (`greet[:5]`) and last 11 characters (`greet[-11:]`).

  * Reverses the entire string (`greet[::-1]`).

  * Slices out the word `"Python"` from the greeting string.

* **String Methods** (using `strM = "Python beginner tutorial"`):

  * `.upper()` — Converts text to uppercase.

  * `.lower()` — Converts text to lowercase.

  * `.capitalize()` — Returns the string with only the first letter capitalized.

  * `.count('t')` — Counts occurrences of `'t'` (`3`).

  * `.replace("Python", "Machine Learning")` — Replaces `"Python"` with `"Machine Learning"`.

### 2. Tuples (Creation, Modification & Access)

Given `t1 = (10, 20, 30)` and `t2 = (40, 50, 60)`:

* **Concatenation:** Combines both tuples into `t_combine = t1 + t2` → `(10, 20, 30, 40, 50, 60)`.

* **Repetition:** Repeats elements 3 times (`t_combine * 3`).

* **Indexing & Slicing:**

  * Accesses the 3rd element (`t_combine[2]`) → `30`.

  * Accesses the first three elements (`t_combine[:3]`) → `(10, 20, 30)`.

  * Accesses the last three elements (`t_combine[-3:]`) → `(40, 50, 60)`.

## 🗂️ Repository Contents

| File Name | Description | 
| ----- | ----- | 
| `Python Funda Assignment 1_ Data Structures - Strings & Tuples.pdf` | Assignment prompt and task instructions. | 
| `Python_Basics.ipynb` | Jupyter / Google Colab notebook containing Python code and outputs. | 
| `README_Python_Assignment1.md` | Project documentation and overview for GitHub. | 

## 🛠️ Tools & Technologies

* **Python 3**

* **Google Colab / Jupyter Notebook**

## 🚀 How to Run

1. Clone this repository or download the `.ipynb` notebook file.

2. Open the notebook in **Google Colab** or **Jupyter Notebook**.

3. Run each code cell sequentially (`Shift + Enter`) and enter your name when prompted in the first cell.
