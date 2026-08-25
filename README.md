# 🔍 Sort and Search Project

A Java-based **Sorting and Searching** project that provides an interactive menu for working with integer arrays.

The project demonstrates the implementation and use of several fundamental sorting and searching algorithms, along with common array operations such as finding the minimum, maximum, average, inserting, replacing, and displaying elements.

---

## 📌 Project Overview

The **Sort and Search Project** consists primarily of two components:

* `SortSearch.java` — Contains the methods for array operations, sorting, and searching.
* `SortSearchTester.java` — Provides an interactive, menu-driven interface through which the user can perform different operations on an array.

The user can either enter their own array values or allow the program to generate random values.

---

## ✨ Features

The project supports the following operations:

### 📊 Array Operations

* Find the minimum value
* Find the maximum value
* Calculate the average
* Replace an element at a specified position
* Insert a new element
* Get the size of the array
* Display array values

### 🔄 Sorting Algorithms

The project provides five sorting algorithms:

* Insertion Sort
* Bubble Sort
* Selection Sort
* Merge Sort
* Quick Sort

### 🔎 Searching Algorithms

Two searching techniques are available:

* Linear Search
* Binary Search

For **Binary Search**, the array can first be sorted using one of the available sorting algorithms.

---

## 🧩 Project Structure

```text
Sort-and-Search-Project/
│
├── SortSearch.java
├── SortSearchTester.java
└── README.md
```

---

## ⚙️ Methods Implemented in `SortSearch`

The `SortSearch` class contains methods for performing different operations on integer arrays.

| Method                           | Description                                    |
| -------------------------------- | ---------------------------------------------- |
| `findMin(int[] n)`               | Finds the minimum value in the array           |
| `findMax(int[] n)`               | Finds the maximum value in the array           |
| `findAvg(int[] n)`               | Calculates the average value                   |
| `replace(int[] n, int l, int v)` | Replaces the value at a specified location     |
| `getSize(int[] n)`               | Returns the size of the array                  |
| `insert(int[] n, int v)`         | Inserts a value at the end of the array        |
| `toString(int[] n)`              | Returns the array values as a formatted string |

---

## 🔄 Sorting Algorithms

### 1. Insertion Sort

Builds the sorted array one element at a time by inserting each element into its appropriate position.

**Time Complexity:**

```text
Best:    O(n)
Average: O(n²)
Worst:   O(n²)
```

---

### 2. Bubble Sort

Repeatedly compares adjacent elements and swaps them when they are in the wrong order.

**Time Complexity:**

```text
Best:    O(n)
Average: O(n²)
Worst:   O(n²)
```

---

### 3. Selection Sort

Repeatedly finds the smallest element from the unsorted portion and places it at the correct position.

**Time Complexity:**

```text
Best:    O(n²)
Average: O(n²)
Worst:   O(n²)
```

---

### 4. Merge Sort

Uses the divide-and-conquer technique by dividing the array into smaller parts, sorting them, and merging the sorted parts.

**Time Complexity:**

```text
Best:    O(n log n)
Average: O(n log n)
Worst:   O(n log n)
```

---

### 5. Quick Sort

Uses a pivot to divide the array into smaller partitions and recursively sorts them.

**Time Complexity:**

```text
Best:    O(n log n)
Average: O(n log n)
Worst:   O(n²)
```

---

## 🔎 Searching Algorithms

### Linear Search

Checks elements one by one until the required value is found.

**Time Complexity:**

```text
Best:    O(1)
Worst:   O(n)
```

Linear Search does not require the array to be sorted.

---

### Binary Search

Repeatedly divides a **sorted array** into two halves to efficiently locate the required value.

**Time Complexity:**

```text
Best:    O(1)
Worst:   O(log n)
```

Because Binary Search requires a sorted array, the program provides the option to sort the array before performing the search.

---

## 🖥️ Program Flow

When the program starts, it:

1. Greets the user.
2. Asks for the number of elements.
3. Allows the user to:

   * Enter their own values, or
   * Generate random values.
4. Displays an interactive menu.
5. Allows the user to perform operations such as:

   * Replace
   * Insert
   * Find minimum
   * Find maximum
   * Find average
   * Display array
   * Search
   * Sort
6. After a search, the user can search for another value using the same search algorithm or return to the main menu.

---

## 📋 Example Menu

```text
Welcome to the Sort and Search Program!

Choose an option:

1. Replace a value
2. Insert a value
3. Find minimum
4. Find maximum
5. Find average
6. Display values
7. Search
8. Sort
9. Exit
```

When the user selects **Sort**, the program provides:

```text
1. Insertion Sort
2. Bubble Sort
3. Selection Sort
4. Merge Sort
5. Quick Sort
```

When the user selects **Search**:

```text
1. Linear Search
2. Binary Search
```

---

## 🛠️ Technologies Used

* **Language:** Java
* **Concepts:** Arrays, Sorting, Searching, Methods, Loops, Conditional Statements, Recursion
* **Interface:** Command-Line / Console

---

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone <repository-url>
```

### 2. Navigate to the project directory

```bash
cd Sort-and-Search-Project
```

### 3. Compile the Java files

```bash
javac SortSearch.java SortSearchTester.java
```

### 4. Run the program

```bash
java SortSearchTester
```

---

## 📚 Learning Outcomes

This project helps develop an understanding of:

* Array manipulation
* Searching algorithms
* Sorting algorithms
* Algorithm efficiency
* Method creation and reuse
* User input handling
* Menu-driven programming
* Divide-and-conquer algorithms
* Recursive programming
* Comparing different algorithmic approaches

---

## 🚀 Possible Improvements

The project can be extended by adding:

* Descending-order sorting
* Additional sorting algorithms such as Heap Sort
* Additional searching algorithms
* Input validation and exception handling
* Performance comparison between sorting algorithms
* Number of comparisons and swaps performed
* Execution-time comparison
* Support for other data types
* A graphical user interface

---

## 👩‍💻 Author

**Niharika Gupta**

B.Tech — Computer Science & Engineering

---

## 📄 License

This project is intended for **educational purposes** and focuses on fundamental sorting, searching, and array manipulation concepts in Java.
