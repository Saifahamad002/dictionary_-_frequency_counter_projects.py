# Python Dictionary & Frequency Counter Projects

## 📌 Overview

This repository contains beginner-to-intermediate Python programs focused on **dictionary operations**, **frequency counting**, and **data processing using loops**.

These exercises helped me understand how dictionaries work as key-value storage and how they can be used to solve real-world problems like counting occurrences and aggregating data.

---

## 📂 Projects Included

### 1. Dictionary Traversal (Student Info)
Learn how to access keys and values from a dictionary.

```
student = { "name": "Rahul",
                "age": 21,
                "course": "Python" }
for s in student:
    print(s, student[s])
```

### 2. Total Marks Calculation
Calculate total marks using dictionary values.

```
marks = {"math": 80,
        "science": 90,
        "english": 70 }
total = 0
for key in marks:
    total += marks[key]

print("Total Marks:", total)
```

### 3. Number Frequency Counter
Count how many times each number appears in a list.

```
number = [1, 2, 2, 3, 3, 3]
freq= {}
for n in number:
    if n in freq:
        freq[n]+=1
    else:
        freq[n]=1
print(freq)
```

### 4. Word Frequency Counter
Count how many times each word appears in a list of strings.

```
Fruit = ["apple", "banana", "apple", "mango"]
freq = {}
for f in Fruit:
    if f in freq:
        freq[f] += 1
    else:
        freq[f] = 1
print(freq)
```
---

## 🧠 Concepts Learned

* Python Dictionaries
* Key-Value Pairs
* Looping Through Dictionaries
* Frequency Counting Logic
* Conditional Statements
* Data Aggregation

---

## 📌 Example Output

### Word Frequency Example

Input:

```python
["apple", "banana", "apple", "mango"]
```

Output:

```text
{'apple': 2, 'banana': 1, 'mango': 1}
```

---

## 🚀 Why This Project Matters

This project helps build foundational skills used in:

* Data Analysis
* Data Cleaning
* Backend Development
* Machine Learning preprocessing

---

## 🛠 Technologies Used

* Python 3

---

## 👨‍💻 Author

**Saif Ahamad**

Aspiring Data Analyst | Python | SQL | Power BI | Excel

---

## ⭐ Learning Outcome

After completing this project, I am confident in:

* Using dictionaries effectively
* Implementing frequency counting logic
* Solving real-world data problems using Python basics
