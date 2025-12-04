# Java Object-Oriented Programming: Input/Output

This document covers the basics of handling input and output in Java using `System.out.println()` for output and the `Scanner` class for input.

## Output using `System.out.println()`

The `System.out.println()` method is the most common way to print output to the console in Java. It prints the argument passed to it and adds a new line.

### Key Points:
- **`System.out`**: An object of the `PrintStream` class that represents the standard output stream.
- **`println()`**: A method of the `PrintStream` class that prints a value and terminates the line.
- **Overloaded Method**: `println()` is overloaded to handle all primitive data types (like `int`, `double`, `char`) and objects (like `String`).

### Examples:

**1. Printing a String Literal**
```java
public class PrintString {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```
**Output:**
```
Hello, World!
```

**2. Printing Variables**
```java
public class PrintVariables {
    public static void main(String[] args) {
        String name = "Alice";
        int age = 30;
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
    }
}
```
**Output:**
```
Name: Alice
Age: 30
```

**3. Printing Expressions**
```java
public class PrintExpression {
    public static void main(String[] args) {
        int x = 10;
        int y = 5;
        System.out.println("The sum of x and y is: " + (x + y));
    }
}
```
**Output:**
```
The sum of x and y is: 15
```

---

## Input using `Scanner` and `System.in`

To get input from the user, you can use the `Scanner` class from the `java.util` package. The `Scanner` class provides methods to read different data types from an input source.

### Key Points:
- **`import java.util.Scanner;`**: You must import the `Scanner` class to use it.
- **`Scanner scanner = new Scanner(System.in);`**: Creates a `Scanner` object that reads from the standard input stream (`System.in`).
- **Input Methods**:
    - `next()`: Reads the next token as a `String`.
    - `nextLine()`: Reads the entire line of input as a `String`.
    - `nextInt()`: Reads the next token as an `int`.
    - `nextDouble()`: Reads the next token as a `double`.
    - `nextBoolean()`: Reads the next token as a `boolean`.

### Examples:

**1. Reading a String**
```java
import java.util.Scanner;

public class ReadString {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter your name: ");
        String name = scanner.nextLine();
        System.out.println("Hello, " + name + "!");
        scanner.close();
    }
}
```
**Sample Interaction:**
```
Enter your name: Bob
Hello, Bob!
```

**2. Reading Numbers**
```java
import java.util.Scanner;

public class ReadNumbers {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter an integer: ");
        int num1 = scanner.nextInt();
        System.out.print("Enter a double: ");
        double num2 = scanner.nextDouble();
        System.out.println("You entered: " + num1 + " and " + num2);
        scanner.close();
    }
}
```
**Sample Interaction:**
```
Enter an integer: 42
Enter a double: 3.14
You entered: 42 and 3.14
```

---

## Problem Set

Here are a few problems to practice using `System.out.println()` and `Scanner`.

### Problem 1: Simple Greeting

Write a program that asks the user for their first name and last name, and then prints a greeting that says "Hello, [First Name] [Last Name]!".

### Problem 2: Area of a Rectangle

Write a program that asks the user for the length and width of a rectangle (as integers) and then calculates and prints the area of the rectangle.

### Problem 3: Simple Calculator

Write a program that asks the user for two numbers and then prints their sum, difference, product, and quotient.

---

## Answer Key

### Solution 1: Simple Greeting

```java
import java.util.Scanner;

public class Greeting {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter your first name: ");
        String firstName = scanner.next();

        System.out.print("Enter your last name: ");
        String lastName = scanner.next();

        System.out.println("Hello, " + firstName + " " + lastName + "!");

        scanner.close();
    }
}
```

### Solution 2: Area of a Rectangle

```java
import java.util.Scanner;

public class RectangleArea {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter the length of the rectangle: ");
        int length = scanner.nextInt();

        System.out.print("Enter the width of the rectangle: ");
        int width = scanner.nextInt();

        int area = length * width;
        System.out.println("The area of the rectangle is: " + area);

        scanner.close();
    }
}
```

### Solution 3: Simple Calculator

```java
import java.util.Scanner;

public class SimpleCalculator {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter the first number: ");
        double num1 = scanner.nextDouble();

        System.out.print("Enter the second number: ");
        double num2 = scanner.nextDouble();

        System.out.println("Sum: " + (num1 + num2));
        System.out.println("Difference: " + (num1 - num2));
        System.out.println("Product: " + (num1 * num2));

        if (num2 != 0) {
            System.out.println("Quotient: " + (num1 / num2));
        } else {
            System.out.println("Cannot divide by zero.");
        }

        scanner.close();
    }
}
```
