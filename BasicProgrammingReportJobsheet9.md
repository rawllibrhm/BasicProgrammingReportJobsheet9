# JOBSHEET 9 - ONE-DIMENSIONAL ARRAYS

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-1D_Arrays-blue)
![Jobsheet](https://img.shields.io/badge/Jobsheet-9-success)
![Class](https://img.shields.io/badge/Class-TI__1I-purple)

## Student Identity

- **Name:** Raul Ibrahim Hernov
- **NIM:** 264107020258
- **Study Program:** D-IV Informatics Engineering
- **Class:** TI_1I
- **Attendance Number:** 25

---

## 1. OBJECTIVE

In this practicum, I learn:

1. The concept of one-dimensional arrays, and how to declare, initialize, and access their elements.
2. How to use one-dimensional arrays with `for` and `foreach` loops to store and process data.
3. How to calculate the total, average, highest value, and lowest value of array elements.
4. How to use simple searching (linear search) and sorting (bubble sort) on an array.
5. How to use arrays to solve case studies from campus life, such as student scores and a campus café.

> [!WARNING]
> **Delete this box before submitting.** The outputs below come from the sample data in the jobsheet and from my own step-by-step calculation. I have not run the programs yet. Run each program, then replace the output blocks with the real output or a screenshot.

---

## 2. LABS & ACTIVITIES

### 2.1 Experiment 1: Declaring, Initializing, Filling, and Displaying Array Elements

In this experiment, I make a program that creates an `int` array with 4 elements, fills it, and displays it in three ways: with a `for` loop, a `foreach` loop, and `Arrays.toString()`.

#### 2.1.1 Program Code Java

The file name is `NumberArray25.java`.

```java
import java.util.Arrays;

public class NumberArray25 {
    public static void main(String[] args) {
        int[] numbers = new int[4];

        numbers[0] = 5;
        numbers[1] = 13;
        numbers[2] = -7;
        numbers[3] = 17;

        // for loop
        for (int i = 0; i < numbers.length; i++) {
            System.out.println("numbers[" + i + "] = " + numbers[i]);
        }

        // foreach loop
        for (int number : numbers) {
            System.out.println(number);
        }

        // Arrays.toString()
        System.out.println(Arrays.toString(numbers));
    }
}
```

#### 2.1.2 Execution Result / Screenshot Output

```
numbers[0] = 5
numbers[1] = 13
numbers[2] = -7
numbers[3] = 17
5
13
-7
17
[5, 13, -7, 17]
```

The output is the same as the reference in the jobsheet.

#### 2.1.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **If the elements of the `numbers` array are changed to 5.0, 12867, 7.5, 2000000, what happens? Why?**

$\color{#1a7f37}{\textbf{Answer:}}$ The program does not compile. The compiler shows an error like this:

```
incompatible types: possible lossy conversion from double to int
```

The array is `int[]`, so it can only keep whole numbers. The values `12867` and `2000000` are fine, but `5.0` and `7.5` are `double` values (they have a decimal part), and Java does not put a `double` into an `int` automatically because the decimal part would be lost.

To fix it, I change the array type to `double[]`:

```java
double[] numbers = new double[4];
numbers[0] = 5.0;
numbers[1] = 12867;
numbers[2] = 7.5;
numbers[3] = 2000000;
```

```
numbers[0] = 5.0
numbers[1] = 12867.0
numbers[2] = 7.5
numbers[3] = 2000000.0
```

$\color{#0969da}{\textbf{Question 2:}}$ **Initialize the array elements at the same time the array is declared.**

$\color{#1a7f37}{\textbf{Answer:}}$ I use curly brackets with the values. The size of the array follows the number of values.

```java
int[] numbers = {5, 13, -7, 17};
```

The output is the same as before. (`new int[]{5, 13, -7, 17}` is another form that gives the same result.)

$\color{#0969da}{\textbf{Question 3:}}$ **Change the display statement to show `doubled`. What is the output? Explain the statement.**

$\color{#1a7f37}{\textbf{Answer:}}$

```java
System.out.println("numbers[" + i + "] = " + numbers[i] + ", doubled = " + (numbers[i] * 2));
```

```
numbers[0] = 5, doubled = 10
numbers[1] = 13, doubled = 26
numbers[2] = -7, doubled = -14
numbers[3] = 17, doubled = 34
```

The statement prints the index, the value of the element, and the value of the element multiplied by 2. The multiplication is inside brackets `( )`, so Java calculates it first and then joins the result into the text. The array itself is not changed, because the program only reads `numbers[i]`.

$\color{#0969da}{\textbf{Question 4:}}$ **If the condition is changed to `i <= 4`, what is the output? Why?**

$\color{#1a7f37}{\textbf{Answer:}}$ The first four lines are printed normally. Then the program stops with an error:

```
numbers[0] = 5
numbers[1] = 13
numbers[2] = -7
numbers[3] = 17
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 4 out of bounds for length 4
```

The array has 4 elements, so the valid indexes are 0 to 3. With `i <= 4`, the loop also runs for `i = 4`, and `numbers[4]` does not exist. This is a runtime error: the program compiles, but it stops while running.

$\color{#0969da}{\textbf{Question 5:}}$ **What is the difference between a `for` loop, a `foreach` loop, and `Arrays.toString()`? When should each be used?**

$\color{#1a7f37}{\textbf{Answer:}}$

| Way | Result | Use it when |
|---|---|---|
| `for` loop | Has an index (`i`), so I can show the position, loop backward or only a part, and change elements. | I need the index, or I want to change or compare elements. |
| `foreach` loop | Shorter and easier to read, but there is no index and it cannot change the array elements. | I only need to read or show every element. |
| `Arrays.toString()` | Shows the whole array in one line, like `[5, 13, -7, 17]`, without a loop. | I want to quickly check or show the whole content of the array. |

---

### 2.2 Experiment 2: SIAKAD Case Study - Entering Student Scores and Pass/Fail Status

In this experiment, I make a program for the Academic Information System (SIAKAD). The lecturer enters the final scores of 10 students, and the program shows the pass/fail status of each student (PASS if the score is more than 70).

#### 2.2.1 Program Code Java

The file name is `ScoreArray25.java`.

```java
import java.util.Scanner;

public class ScoreArray25 {
    public static void main(String[] args) {
        int[] finalScores = new int[10];
        Scanner input = new Scanner(System.in);

        for (int i = 0; i < finalScores.length; i++) {
            System.out.print("Enter the score for student #" + (i + 1) + ": ");
            finalScores[i] = input.nextInt();
        }

        for (int i = 0; i < finalScores.length; i++) {
            String status = (finalScores[i] > 70) ? "PASS" : "FAIL";
            System.out.println("Student #" + (i + 1) + ": " + finalScores[i] + " (" + status + ")");
        }

        input.close();
    }
}
```

#### 2.2.2 Execution Result / Screenshot Output

Input scores: 85, 60, 72, 90, 45, 78, 66, 95, 50, 71.

```
Enter the score for student #1: 85
Enter the score for student #2: 60
Enter the score for student #3: 72
Enter the score for student #4: 90
Enter the score for student #5: 45
Enter the score for student #6: 78
Enter the score for student #7: 66
Enter the score for student #8: 95
Enter the score for student #9: 50
Enter the score for student #10: 71
Student #1: 85 (PASS)
Student #2: 60 (FAIL)
Student #3: 72 (PASS)
Student #4: 90 (PASS)
Student #5: 45 (FAIL)
Student #6: 78 (PASS)
Student #7: 66 (FAIL)
Student #8: 95 (PASS)
Student #9: 50 (FAIL)
Student #10: 71 (PASS)
```

The status uses the conditional operator `(condition) ? "PASS" : "FAIL"`. The score 71 is PASS because 71 is more than 70.

#### 2.2.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **What does the condition `i < finalScores.length` mean?**

$\color{#1a7f37}{\textbf{Answer:}}$ `finalScores.length` is the number of elements of the array (10). The loop runs while `i` is less than 10, so `i` is 0, 1, 2, ..., 9. These are exactly the valid indexes of the array. The loop stops when `i` is 10, so the program never reads outside the array. Using `length` also means the loop is still correct if I change the size of the array.

$\color{#0969da}{\textbf{Question 2:}}$ **Display only the scores of students who passed. Explain the flow.**

$\color{#1a7f37}{\textbf{Answer:}}$

```java
for (int i = 0; i < finalScores.length; i++) {
    if (finalScores[i] > 70) {
        System.out.println("Student #" + (i + 1) + ": " + finalScores[i]);
    }
}
```

```
Student #1: 85
Student #3: 72
Student #4: 90
Student #6: 78
Student #8: 95
Student #10: 71
```

The flow: the loop visits every element from index 0 to 9. For each element, the `if` checks if the score is more than 70. If it is true, the program prints the student number and the score. If it is false, the program prints nothing and goes to the next element.

$\color{#0969da}{\textbf{Question 3:}}$ **Change the loops in steps 4 and 5 to `foreach` loops. Can all parts be converted?**

$\color{#1a7f37}{\textbf{Answer:}}$ Only the display part (step 5) can be converted well.

Step 5 (display) with `foreach`:

```java
int no = 1;
for (int score : finalScores) {
    String status = (score > 70) ? "PASS" : "FAIL";
    System.out.println("Student #" + no + ": " + score + " (" + status + ")");
    no++;
}
```

The result is the same, but `foreach` has no index, so I need an extra variable (`no`) to print the student number.

Step 4 (input) **cannot** be converted correctly:

```java
for (int score : finalScores) {
    score = input.nextInt();   // this only changes the copy "score"
}
```

This code compiles, but `score` is only a copy of the element. The value that the user types is not saved to the array, so the array is still filled with 0. To fill the elements, I need the index, so the input part must stay as a `for` loop.

$\color{#0969da}{\textbf{Question 4:}}$ **Also display the number of students who passed and who failed.**

$\color{#1a7f37}{\textbf{Answer:}}$ I add two counters before the display loop, and print them after the loop.

```java
int passCount = 0;
int failCount = 0;

for (int i = 0; i < finalScores.length; i++) {
    String status = (finalScores[i] > 70) ? "PASS" : "FAIL";
    System.out.println("Student #" + (i + 1) + ": " + finalScores[i] + " (" + status + ")");
    if (finalScores[i] > 70) {
        passCount++;
    } else {
        failCount++;
    }
}

System.out.println("Number of students who passed: " + passCount);
System.out.println("Number of students who failed: " + failCount);
```

```
Number of students who passed: 6
Number of students who failed: 4
```

Check: the scores that are more than 70 are 85, 72, 90, 78, 95, and 71 (6 students). The other 4 students failed.

---

### 2.3 Experiment 3: Arithmetic Operations on Arrays - Total, Average, Highest and Lowest Scores

In this experiment, I continue the SIAKAD case study to make a summary of the student scores: total, average, highest score, lowest score, and class grade.

#### 2.3.1 Program Code Java

The file name is `AverageScoreArray25.java`.

```java
import java.util.Scanner;

public class AverageScoreArray25 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        int[] studentScores = new int[10];
        int total = 0;
        double average;

        for (int i = 0; i < studentScores.length; i++) {
            System.out.print("Enter the score for student #" + (i + 1) + ": ");
            studentScores[i] = input.nextInt();
            total += studentScores[i];
        }

        average = (double) total / studentScores.length;
        System.out.println("Total score: " + total);
        System.out.println("Average: " + average);

        int highest = studentScores[0];
        int lowest = studentScores[0];
        for (int i = 1; i < studentScores.length; i++) {
            if (studentScores[i] > highest) highest = studentScores[i];
            if (studentScores[i] < lowest) lowest = studentScores[i];
        }
        System.out.println("Highest score: " + highest);
        System.out.println("Lowest score: " + lowest);

        String category;
        if (average >= 85) {
            category = "EXCELLENT";
        } else if (average >= 70) {
            category = "GOOD";
        } else {
            category = "NEEDS IMPROVEMENT";
        }
        System.out.println("Class grade: " + category);

        input.close();
    }
}
```

#### 2.3.2 Execution Result / Screenshot Output

Input scores: 85, 60, 72, 90, 45, 78, 66, 95, 50, 71.

```
Enter the score for student #1: 85
Enter the score for student #2: 60
Enter the score for student #3: 72
Enter the score for student #4: 90
Enter the score for student #5: 45
Enter the score for student #6: 78
Enter the score for student #7: 66
Enter the score for student #8: 95
Enter the score for student #9: 50
Enter the score for student #10: 71
Total score: 712
Average: 71.2
Highest score: 95
Lowest score: 45
Class grade: GOOD
```

Check: 85 + 60 + 72 + 90 + 45 + 78 + 66 + 95 + 50 + 71 = 712, and 712 / 10 = 71.2. The average is 71.2, which is at least 70 but less than 85, so the class grade is GOOD.

The highest and lowest values start from the first element (`studentScores[0]`). Then the loop starts from index 1 and compares each element with the current highest and lowest.

#### 2.3.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **Display the number of students who passed (score > 70).**

$\color{#1a7f37}{\textbf{Answer:}}$

```java
int passCount = 0;
for (int i = 0; i < studentScores.length; i++) {
    if (studentScores[i] > 70) {
        passCount++;
    }
}
System.out.println("Students who passed: " + passCount);
```

```
Students who passed: 6
```

$\color{#0969da}{\textbf{Question 2:}}$ **Accept the number of array elements from user input.**

$\color{#1a7f37}{\textbf{Answer:}}$ The program reads the number first, then creates the array with that size. All loops already use `length`, so the total, average, highest, and lowest values are still correct. I also check that the number is at least 1, because the program uses `studentScores[0]`.

```java
Scanner input = new Scanner(System.in);

System.out.print("Enter the number of students: ");
int n = input.nextInt();

if (n < 1) {
    System.out.println("The number of students must be at least 1.");
} else {
    int[] studentScores = new int[n];
    int total = 0;

    for (int i = 0; i < studentScores.length; i++) {
        System.out.print("Enter the score for student #" + (i + 1) + ": ");
        studentScores[i] = input.nextInt();
        total += studentScores[i];
    }

    double average = (double) total / studentScores.length;
    int highest = studentScores[0];
    int lowest = studentScores[0];
    for (int i = 1; i < studentScores.length; i++) {
        if (studentScores[i] > highest) highest = studentScores[i];
        if (studentScores[i] < lowest) lowest = studentScores[i];
    }

    System.out.println("Total score: " + total);
    System.out.println("Average: " + average);
    System.out.println("Highest score: " + highest);
    System.out.println("Lowest score: " + lowest);
}
```

Test with 5 students (70, 80, 90, 60, 100):

```
Enter the number of students: 5
Enter the score for student #1: 70
Enter the score for student #2: 80
Enter the score for student #3: 90
Enter the score for student #4: 60
Enter the score for student #5: 100
Total score: 400
Average: 80.0
Highest score: 100
Lowest score: 60
```

$\color{#0969da}{\textbf{Question 3:}}$ **Why `(double) total / studentScores.length` and not `total / studentScores.length`?**

$\color{#1a7f37}{\textbf{Answer:}}$ `total` and `studentScores.length` are both `int`. In Java, dividing an `int` by an `int` gives an `int`, and the decimal part is cut off. So `712 / 10` would give `71`, not `71.2`. The cast `(double) total` changes `total` to a `double` before the division, so Java does a decimal division, and the result is `71.2`. The cast must be before the division. If I write `(double) (total / studentScores.length)`, the division is already done as integers and the decimal part is already lost.

---

### 2.4 Experiment 4: Simple Searching and Sorting

In this experiment, I use linear search to find a score in an array, and bubble sort to sort the scores from the smallest to the largest.

#### 2.4.1 Part A - Linear Search

The file name is `ScoreSearch25.java`.

```java
public class ScoreSearch25 {
    public static void main(String[] args) {
        int[] scores = {78, 65, 90, 55, 88, 72};
        int key = 90;
        boolean found = false;

        for (int i = 0; i < scores.length; i++) {
            if (scores[i] == key) {
                System.out.println("Score " + key + " was found at index " + i);
                found = true;
                break;
            }
        }
        if (!found) {
            System.out.println("Score " + key + " was not found.");
        }
    }
}
```

Result with `key = 90`:

```
Score 90 was found at index 2
```

Result after I change `key` to 100:

```
Score 100 was not found.
```

#### 2.4.2 Part B - Bubble Sort

The file name is `ScoreSort25.java`.

```java
import java.util.Arrays;

public class ScoreSort25 {
    public static void main(String[] args) {
        int[] scores = {78, 65, 90, 55, 88, 72};

        for (int i = 0; i < scores.length - 1; i++) {
            for (int j = 0; j < scores.length - 1 - i; j++) {
                if (scores[j] > scores[j + 1]) {
                    int temp = scores[j];
                    scores[j] = scores[j + 1];
                    scores[j + 1] = temp;
                }
            }
        }
        System.out.println(Arrays.toString(scores));
    }
}
```

```
[55, 65, 72, 78, 88, 90]
```

#### 2.4.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **Explain the meaning of `break;` in the Part A code.**

$\color{#1a7f37}{\textbf{Answer:}}$ `break;` stops the loop right away. When the program finds the key, there is no need to check the other elements, so it leaves the loop. Without `break`, the loop continues to the end of the array, which wastes time. If the key appears more than once, the program would also print the message more than once.

$\color{#0969da}{\textbf{Question 2:}}$ **Accept the number of elements, the array contents, and the key from user input, then print the index.**

$\color{#1a7f37}{\textbf{Answer:}}$

```java
import java.util.Scanner;

public class ScoreSearch25 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        System.out.print("Number of elements: ");
        int n = input.nextInt();
        int[] scores = new int[n];

        for (int i = 0; i < scores.length; i++) {
            System.out.print("Enter score #" + (i + 1) + ": ");
            scores[i] = input.nextInt();
        }

        System.out.print("Value to search (key): ");
        int key = input.nextInt();
        boolean found = false;

        for (int i = 0; i < scores.length; i++) {
            if (scores[i] == key) {
                System.out.println("Score " + key + " was found at index " + i);
                found = true;
                break;
            }
        }
        if (!found) {
            System.out.println("Score " + key + " was not found.");
        }

        input.close();
    }
}
```

```
Number of elements: 6
Enter score #1: 78
Enter score #2: 65
Enter score #3: 90
Enter score #4: 55
Enter score #5: 88
Enter score #6: 72
Value to search (key): 88
Score 88 was found at index 4
```

$\color{#0969da}{\textbf{Question 3:}}$ **Make the "not found" message more informative.**

$\color{#1a7f37}{\textbf{Answer:}}$ I change the message in the `if (!found)` part so that it shows the key and the size of the array:

```java
if (!found) {
    System.out.println("The value you are looking for was not found.");
    System.out.println("Searched value : " + key);
    System.out.println("Checked        : " + scores.length + " elements, no element has this value.");
}
```

```
The value you are looking for was not found.
Searched value : 100
Checked        : 6 elements, no element has this value.
```

$\color{#0969da}{\textbf{Question 4:}}$ **Explain step by step how the bubble sort in Part B works, using the test data.**

$\color{#1a7f37}{\textbf{Answer:}}$ Bubble sort compares two neighbor elements (`scores[j]` and `scores[j + 1]`). If the left one is bigger, they swap places. After one full pass, the biggest value among the unsorted elements moves to the end, like a bubble that goes up. The outer loop repeats this for `length - 1` passes. The inner loop is `length - 1 - i` because the last `i` elements are already in the correct place.

Test data: `[78, 65, 90, 55, 88, 72]`

| Pass | Comparisons (swap = yes) | Array after the pass |
|---|---|---|
| 1 | 78>65 swap, 78>90 no, 90>55 swap, 90>88 swap, 90>72 swap | `[65, 78, 55, 88, 72, 90]` |
| 2 | 65>78 no, 78>55 swap, 78>88 no, 88>72 swap | `[65, 55, 78, 72, 88, 90]` |
| 3 | 65>55 swap, 65>78 no, 78>72 swap | `[55, 65, 72, 78, 88, 90]` |
| 4 | 55>65 no, 65>72 no | `[55, 65, 72, 78, 88, 90]` |
| 5 | 55>65 no | `[55, 65, 72, 78, 88, 90]` |

After pass 1, the biggest value (90) is at the end. After pass 2, the second biggest (88) is in place, and so on. The final result is `[55, 65, 72, 78, 88, 90]`. In this data the array is already sorted after pass 3, but the program still does passes 4 and 5, because this version has no check to stop early.

The swap uses a temporary variable `temp`, so that no value is lost:

```java
int temp = scores[j];
scores[j] = scores[j + 1];
scores[j + 1] = temp;
```

$\color{#0969da}{\textbf{Question 5:}}$ **Sort the array from the largest to the smallest (descending).**

$\color{#1a7f37}{\textbf{Answer:}}$ I change the comparison sign from `>` to `<`. Now the smaller value moves to the right, so the biggest value comes first.

```java
if (scores[j] < scores[j + 1]) {
    int temp = scores[j];
    scores[j] = scores[j + 1];
    scores[j + 1] = temp;
}
```

```
[90, 88, 78, 72, 65, 55]
```

---

## 3. ASSIGNMENTS

### 3.1 Assignment 1: Managing Student Scores

The program stores student scores in an array. It asks for the number of scores, reads every score, then shows the average, the highest and lowest scores, and the list of all scores with the pass/fail status (PASS if the score is more than 70, the same rule as Experiment 2).

#### 3.1.1 Program Code Java

The file name is `StudentScores25.java`.

```java
import java.util.Scanner;

public class StudentScores25 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        System.out.print("Enter the number of student scores: ");
        int n = input.nextInt();

        if (n < 1) {
            System.out.println("The number of scores must be at least 1.");
        } else {
            int[] scores = new int[n];
            int total = 0;

            // Enter each score
            for (int i = 0; i < scores.length; i++) {
                System.out.print("Enter the score for student #" + (i + 1) + ": ");
                scores[i] = input.nextInt();
                total += scores[i];
            }

            // Average, highest, and lowest
            double average = (double) total / scores.length;
            int highest = scores[0];
            int lowest = scores[0];
            for (int i = 1; i < scores.length; i++) {
                if (scores[i] > highest) highest = scores[i];
                if (scores[i] < lowest) lowest = scores[i];
            }

            System.out.println();
            System.out.println("Average score: " + average);
            System.out.println("Highest score: " + highest);
            System.out.println("Lowest score: " + lowest);

            // All scores with the pass/fail status
            System.out.println();
            System.out.println("List of student scores:");
            for (int i = 0; i < scores.length; i++) {
                String status = (scores[i] > 70) ? "PASS" : "FAIL";
                System.out.println("Student #" + (i + 1) + ": " + scores[i] + " (" + status + ")");
            }
        }

        input.close();
    }
}
```

How the program works:

- The size of the array comes from the number that the user enters, and the program checks that it is at least 1 (the program uses `scores[0]`).
- The total is added in the same loop as the input. The average uses `(double) total / scores.length`, so the decimal part is kept.
- The highest and lowest values start from `scores[0]`, then the loop compares the other elements.
- The status is PASS only if the score is more than 70, so a score of exactly 70 is FAIL.

#### 3.1.2 Execution Result / Screenshot Output

```
Enter the number of student scores: 5
Enter the score for student #1: 80
Enter the score for student #2: 65
Enter the score for student #3: 90
Enter the score for student #4: 70
Enter the score for student #5: 55

Average score: 72.0
Highest score: 90
Lowest score: 55

List of student scores:
Student #1: 80 (PASS)
Student #2: 65 (FAIL)
Student #3: 90 (PASS)
Student #4: 70 (FAIL)
Student #5: 55 (FAIL)
```

Check: 80 + 65 + 90 + 70 + 55 = 360, and 360 / 5 = 72.0.

Test with a wrong number of scores:

```
Enter the number of student scores: 0
The number of scores must be at least 1.
```

---

### 3.2 Assignment 2: Campus Café Ordering Application

The program has a fixed café menu (an array of names and an array of prices). It shows the menu, lets the user search a menu name with linear search, records the orders, and shows the order list with the total cost.

#### 3.2.1 Program Code Java

The file name is `CafeOrder25.java`.

```java
import java.util.Scanner;

public class CafeOrder25 {

    // Linear search: returns the index of the name in the menu, or -1 if it is not found
    static int findMenu(String[] menu, String name) {
        for (int i = 0; i < menu.length; i++) {
            if (menu[i].equalsIgnoreCase(name)) {
                return i;
            }
        }
        return -1;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String[] menu = {"Fried Rice", "Fried Noodles", "Toast", "French Fries",
                "Pulled Tea", "Cappuccino", "Chocolate Ice"};
        int[] prices = {15000, 13000, 10000, 12000, 8000, 18000, 20000};

        // Show the menu
        System.out.println("===== CAMPUS CAFE MENU =====");
        for (int i = 0; i < menu.length; i++) {
            System.out.println((i + 1) + ". " + menu[i] + " - Rp" + prices[i]);
        }

        // Menu search feature
        String again;
        do {
            System.out.print("\nSearch menu name: ");
            String keyword = sc.nextLine().trim();
            int found = findMenu(menu, keyword);

            if (found != -1) {
                System.out.println(menu[found] + " is available. Price: Rp" + prices[found]);
            } else {
                System.out.println("Sorry, \"" + keyword + "\" is not available in the menu.");
            }

            System.out.print("Search again? (y/n): ");
            again = sc.nextLine();
        } while (again.equalsIgnoreCase("y"));

        // Ordering feature
        int numItems;
        do {
            System.out.print("\nNumber of items to order: ");
            numItems = sc.nextInt();
            sc.nextLine();
            if (numItems < 1) {
                System.out.println("The number of items must be at least 1.");
            }
        } while (numItems < 1);

        String[] orders = new String[numItems];   // names of the ordered items
        int[] orderPrices = new int[numItems];    // price of each ordered item
        int total = 0;

        for (int i = 0; i < numItems; i++) {
            int index;
            do {
                System.out.print("Item #" + (i + 1) + " menu name: ");
                String name = sc.nextLine().trim();
                index = findMenu(menu, name);
                if (index == -1) {
                    System.out.println("Menu \"" + name + "\" is not available. Please try again.");
                }
            } while (index == -1);

            orders[i] = menu[index];
            orderPrices[i] = prices[index];
            total += prices[index];
        }

        // Order list and total cost
        System.out.println("\n===== ORDER LIST =====");
        for (int i = 0; i < orders.length; i++) {
            System.out.printf("%d. %-15s Rp%d%n", (i + 1), orders[i], orderPrices[i]);
        }
        System.out.println("------------------------------");
        System.out.println("Total cost : Rp" + total);

        sc.close();
    }
}
```

How the program works:

- `findMenu()` is the linear search. It checks the menu names one by one from index 0, and returns the index when the name is found, or -1 when it is not found. It uses `equalsIgnoreCase`, so "toast" and "Toast" are the same. I use this one function for both the search feature and the order validation, so I do not write the search code twice.
- In the ordering part, the `do-while` loop asks again until the menu name exists (`index != -1`).
- The ordered names are saved in a separate array `orders`, not in the `menu` array. The price of each item is saved in `orderPrices`, and `total` is added at the same time.
- The order list is printed with `printf` and `%-15s`, so the names are written in a column and the prices are lined up.

#### 3.2.2 Execution Result / Screenshot Output

```
===== CAMPUS CAFE MENU =====
1. Fried Rice - Rp15000
2. Fried Noodles - Rp13000
3. Toast - Rp10000
4. French Fries - Rp12000
5. Pulled Tea - Rp8000
6. Cappuccino - Rp18000
7. Chocolate Ice - Rp20000

Search menu name: toast
Toast is available. Price: Rp10000
Search again? (y/n): y

Search menu name: Pizza
Sorry, "Pizza" is not available in the menu.
Search again? (y/n): n

Number of items to order: 3
Item #1 menu name: Fried Rice
Item #2 menu name: burger
Menu "burger" is not available. Please try again.
Item #2 menu name: pulled tea
Item #3 menu name: Cappuccino

===== ORDER LIST =====
1. Fried Rice      Rp15000
2. Pulled Tea      Rp8000
3. Cappuccino      Rp18000
------------------------------
Total cost : Rp41000
```

Check: 15000 + 8000 + 18000 = 41000. The invalid menu name "burger" is rejected and the program asks again for item #2. The name "pulled tea" (lowercase) is accepted, and the order list shows the correct menu name "Pulled Tea".

---

## 4. CONCLUSION

From this practicum, I learn that a one-dimensional array keeps many values of the same type in one variable, and every element is accessed by its index. The index starts at 0 and the last index is `length - 1`. Using an index outside this range causes `ArrayIndexOutOfBoundsException` at run time, so loop conditions must use `i < array.length`.

I also learn that a `for` loop is needed when I need the index (to fill the array, to compare elements, or to show the position), while a `foreach` loop is good for only reading the elements. With one loop I can calculate the total, the average, the highest value, and the lowest value. For the average, the total must be changed to `double` before the division, or the decimal part is lost. Linear search checks the elements one by one and stops with `break` when the value is found. Bubble sort compares neighbor elements and swaps them, and the order (ascending or descending) depends on the comparison sign. A good use of an array is a fixed list of data, such as the scores of a class or a café menu, where the size is known when the array is created.
