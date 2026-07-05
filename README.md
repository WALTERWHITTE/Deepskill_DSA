# DeepSkillDsa

# Data Structures and Algorithms Using Java

## Overview

**DeepSkillDsa** is a Java-based project that demonstrates the implementation of important **Data Structures and Algorithms (DSA)** concepts through real-world application scenarios.

The project focuses on selecting suitable data structures, implementing algorithms, analyzing time complexity, and understanding performance optimization.

---

# Technologies Used

- Java 17
- IntelliJ IDEA
- Object-Oriented Programming
- Data Structures
- Algorithms
- Git & GitHub

---

# Project Structure

```
DeepSkillDsa
│
└── src
    │
    ├── inventory
    │   ├── Product.java
    │   └── InventoryTest.java
    │
    ├── search
    │   ├── Product.java
    │   └── SearchTest.java
    │
    ├── sorting
    │   ├── Order.java
    │   └── SortingTest.java
    │
    ├── employee
    │   ├── Employee.java
    │   └── EmployeeTest.java
    │
    ├── task
    │   ├── Task.java
    │   ├── TaskLinkedList.java
    │   └── TaskTest.java
    │
    ├── library
    │   ├── Book.java
    │   └── LibraryTest.java
    │
    └── forecasting
        ├── FinancialForecast.java
        └── ForecastTest.java
```

---

# Implemented DSA Concepts

## 1. Inventory Management System

### Scenario

A warehouse inventory system requires efficient storage and retrieval of products.

### Data Structure Used

**HashMap**

Products are stored using:

```
Product ID → Product Object
```

### Operations Implemented

- Add product
- Update product quantity
- Delete product
- Display inventory

### Complexity Analysis

| Operation | Time Complexity |
|---|---|
| Add Product | O(1) Average |
| Search Product | O(1) Average |
| Update Product | O(1) Average |
| Delete Product | O(1) Average |

### Advantages

- Fast lookup using product ID
- Efficient updates
- Suitable for large inventories

---

# 2. E-Commerce Search Function

## Scenario

An e-commerce platform requires fast product searching.

## Algorithms Implemented

### Linear Search

Checks every product sequentially.

Complexity:

| Case | Complexity |
|---|---|
| Best | O(1) |
| Average | O(n) |
| Worst | O(n) |

---

### Binary Search

Searches sorted data by repeatedly dividing the search space.

Complexity:

| Case | Complexity |
|---|---|
| Best | O(1) |
| Average | O(log n) |
| Worst | O(log n) |

---

## Comparison

| Linear Search | Binary Search |
|---|---|
| Works on unsorted data | Requires sorted data |
| Simple implementation | Faster for large datasets |
| O(n) | O(log n) |

---

# 3. Sorting Customer Orders

## Scenario

Customer orders are sorted based on total order value.

## Algorithms Implemented

### Bubble Sort

A simple comparison-based sorting algorithm.

Complexity:

```
Best: O(n)
Average: O(n²)
Worst: O(n²)
```

---

### Quick Sort

Uses divide-and-conquer technique.

Complexity:

```
Best: O(n log n)
Average: O(n log n)
Worst: O(n²)
```

---

## Comparison

| Bubble Sort | Quick Sort |
|---|---|
| Easy to understand | Faster for large data |
| More comparisons | Divide and conquer |
| Suitable for small data | Suitable for large data |

---

# 4. Employee Management System

## Scenario

A company needs to manage employee records efficiently.

## Data Structure Used

**Array**

## Operations Implemented

- Add employee
- Search employee
- Traverse employees
- Delete employee

## Complexity Analysis

| Operation | Complexity |
|---|---|
| Add | O(1) |
| Search | O(n) |
| Traverse | O(n) |
| Delete | O(n) |

---

## Array Advantages

- Fast index-based access
- Simple implementation
- Memory efficient for fixed data

## Limitations

- Fixed size
- Difficult insertion and deletion
- Requires continuous memory

---

# 5. Task Management System

## Scenario

A task manager requires dynamic storage of tasks.

## Data Structure Used

**Singly Linked List**

## Operations Implemented

- Add task
- Search task
- Delete task
- Traverse tasks

---

## Complexity Analysis

| Operation | Complexity |
|---|---|
| Add Task | O(1) |
| Search Task | O(n) |
| Traverse | O(n) |
| Delete | O(n) |

---

## Linked List Advantages

- Dynamic memory allocation
- Easy insertion and deletion
- No fixed size limitation

---

# 6. Library Management System

## Scenario

A library system allows users to search books by title.

## Algorithms Used

- Linear Search
- Binary Search

---

## Linear Search

Suitable for:

- Small collections
- Unsorted books

Complexity:

```
O(n)
```

---

## Binary Search

Suitable for:

- Large collections
- Sorted book lists

Complexity:

```
O(log n)
```

---

# 7. Financial Forecasting System

## Scenario

Predict future financial values based on growth rates.

## Algorithm Used

**Recursion**

---

## Recursive Approach

The future value is calculated by repeatedly applying growth:

```
Future Value =
Current Value × (1 + Growth Rate)
```

until the required number of years is reached.

---

## Complexity Analysis

Recursive Solution:

```
Time Complexity: O(n)
Space Complexity: O(n)
```

Optimized Solution:

```
Time Complexity: O(log n)
Space Complexity: O(1)
```

---

# How to Run the Project

## Using IntelliJ IDEA

1. Open IntelliJ IDEA.

2. Select:

```
File → Open
```

3. Choose:

```
DeepSkillDsa
```

4. Open any test class.

Example:

```
InventoryTest.java
SearchTest.java
SortingTest.java
EmployeeTest.java
TaskTest.java
LibraryTest.java
ForecastTest.java
```

5. Right-click the class.

6. Select:

```
Run
```

---

# Learning Outcomes

This project demonstrates:

- Arrays
- HashMap
- Linked Lists
- Searching Algorithms
- Sorting Algorithms
- Recursion
- Big O Analysis
- Algorithm Optimization
- Data Structure Selection

---

# Future Improvements

Possible enhancements:

- Add database integration
- Add GUI using JavaFX
- Add JUnit test cases
- Add Maven/Gradle support
- Add performance benchmarking
- Add advanced data structures:
  - Trees
  - Graphs
  - Heaps
  - Tries

---

# Author

**Ashwin Sekar**

---

# License

This project is created for educational and learning purposes.
