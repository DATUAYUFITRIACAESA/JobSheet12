# JOBSHEET 12: Functions 1

**Student Identity:**
* **Name:** Datu Ayu Fitria Ceasa
* **NIM:** 264107020087
* **Class / Present number:** 1I / 06

---

## Objectives
1. Understand how to use static functions in Java with parameters and return values.
2. Write programs using static functions and execute those functions.
3. Use `varargs` parameters and compare programs written with and without functions.

---

## 2. Practical Work

### 2.1 Experiment 1: Creating a Function Without Parameters

#### Implementation (`Cafe06.java`)
```java
package Jobsheet12;

public class Cafe06 {
    public static void Menu() {
        System.out.println("===== CAFE RESTAURANT MENU =====");
        System.out.println("1. Black Coffee - Rp 15,000");
        System.out.println("2. Cappuccino - Rp 20,000");
        System.out.println("3. Latte - Rp 22,000");
        System.out.println("4. Teh Tarik - Rp 12,000");
        System.out.println("5. Toast - Rp 10,000");
        System.out.println("6. Fried Noodles - Rp 18,000");
        System.out.println("================================");
        System.out.println("Please choose the menu you would like.");
    }

    public static void main(String[] args) {
        Menu();
    }
}
```
![Output](/cafe.png)

#### Questions & Answers
1. **Does a function without parameters always have to be of type `void`? Explain, then give one example of a parameterless function that returns a value in the context of the cafe program.**
   * **Answer:** No, a parameterless function does not have to be `void`. A function without parameters can return any data type (`int`, `double`, `String`, `boolean`, etc.) whenever it needs to compute or retrieve a fixed/internal value and pass it back to the caller.
   * **Example:**
     ```java
     public static int menuCount() {
         return 6;
     }
     ```

2. **Call `Menu()` three times inside `main`, then compare it with writing the statements directly in `main` three times without a function. How many lines of code must be written in each approach, and what are the benefits of using functions?**
   * **Line Count Comparison:**
     * **With `Menu()` function:** 11 lines for the `Menu()` declaration + 3 lines of calls in `main` = **14 lines** of core logic.
     * **Without a function:** 9 `System.out.println` statements × 3 repetitions = **27 lines** of duplicated code inside `main`.
   * **Benefits:** Eliminates code duplication (DRY principle), improves readability, makes maintenance easier (updating a price or item only requires editing one place), and modularizes the program.

3. **Remove the `static` keyword from `Menu()`, then compile the program. What error message appears and why?**
   * **Error Message:**
     ```text
     non-static method Menu() cannot be referenced from a static context
     ```
   * **Explanation:** The `main` method is declared `static`, meaning it belongs to the class itself and runs without creating an object instance. A non-static method belongs to an instance (object) of the class, so `main` cannot call `Menu()` directly unless `Menu()` is also `static` or called through an instantiated object (`new CafeAttendanceNo().Menu()`).

4. **Move the declaration of `Menu()` below `main`, then run the program. Does the result change? Describe the execution flow and why the declaration order does not matter.**
   * **Result:** No, the output remains identical.
   * **Execution Flow:**
     1. The JVM starts execution at the `public static void main(String[] args)` entry point.
     2. Inside `main`, the statement `Menu();` is encountered, pausing `main` and jumping control to the `Menu()` method.
     3. All `System.out.println(...)` statements inside `Menu()` execute sequentially from top to bottom.
     4. Once `Menu()` finishes, control returns to `main`, which reaches its closing brace and terminates the program.
   * **Why Order Doesn't Matter:** Java compiles the entire class structure into bytecode before executing anything, resolving all method signatures in the class symbol table regardless of their physical order in the source file.

---

### 2.2 Experiment 2: Creating a Function With Parameters

#### Implementation (`Cafe06.java`)
```java
package Jobsheet12;

public class Cafe06 {
    public static void Menu(String customerName, boolean isMember) {
        System.out.println("Welcome, " + customerName + "!");

        if (isMember) {
            System.out.println("You are a member, enjoy 10% off every purchase!");
        }

        System.out.println("===== CAFE RESTAURANT MENU =====");
        System.out.println("1. Black Coffee - Rp 15,000");
        System.out.println("2. Cappuccino - Rp 20,000");
        System.out.println("3. Latte - Rp 22,000");
        System.out.println("4. Teh Tarik - Rp 12,000");
        System.out.println("5. Toast - Rp 10,000");
        System.out.println("6. Fried Noodles - Rp 18,000");
        System.out.println("================================");
        System.out.println("Please choose the menu you would like.");
    }

    public static void main(String[] args) {
        Menu("Andi", true);
        Menu("Budi", false);
    }
}
```
![Output](/cafe2.png)

#### Questions & Answers
1. **What is the purpose of parameters in a function? Compare `Menu("Andi", true)` and `Menu("Budi", false)`.**
   * **Purpose:** Parameters allow a function to accept external input data so its behavior and output can adapt dynamically without rewriting the function.
   * **Comparison:**
     * `Menu("Andi", true)` prints `"Welcome, Andi!"` and—because `isMember` is `true`—also prints `"You are a member, enjoy 10% off every purchase!"` before the menu.
     * `Menu("Budi", false)` prints `"Welcome, Budi!"` and skips the member discount message because `isMember` evaluates to `false`.

2. **Explain the difference between a parameter and an argument using `Menu(String customerName, boolean isMember)` and `Menu("Andi", true)`.**
   * **Parameter:** The placeholder variables defined in the function signature to receive input—specifically `String customerName` and `boolean isMember` in `public static void Menu(String customerName, boolean isMember)`.
   * **Argument:** The actual concrete values passed into the function when it is invoked—specifically `"Andi"` and `true` in `Menu("Andi", true)`.

3. **Try calling `Menu()` and `Menu(true, "Andi")`. Write down the error messages and the rules arguments must follow.**
   * **Error for `Menu()`:**
     ```text
     method Menu in class CafeAttendanceNo cannot be applied to given types;
       required: String,boolean
       found:    no arguments
       reason: actual and formal argument lists differ in length
     ```
   * **Error for `Menu(true, "Andi")`:**
     ```text
     incompatible types: boolean cannot be converted to String
     ```
   * **Rules for Arguments:**
     1. **Count:** The number of arguments passed must match the number of parameters declared.
     2. **Data Type & Order:** Each argument must match (or be implicitly convertible to) the exact data type of the corresponding parameter in the exact order declared.

4. **Modified Program (`visitHour` + `Scanner` input for "Budi", member, at `15:00`):**
   ```java
   package Jobsheet12;

   import java.util.Scanner;

   public class CafeAttendanceNo {
       public static void Menu(String customerName, boolean isMember, int visitHour) {
           System.out.println("Welcome, " + customerName + "!");

           if (isMember) {
               System.out.println("You are a member, enjoy 10% off every purchase!");
           }

           if (visitHour >= 14 && visitHour <= 16) {
               System.out.println("Happy Hour! 20% discount on all drinks");
           }

           System.out.println("===== CAFE RESTAURANT MENU =====");
           System.out.println("1. Black Coffee - Rp 15,000");
           System.out.println("2. Cappuccino - Rp 20,000");
           System.out.println("3. Latte - Rp 22,000");
           System.out.println("4. Teh Tarik - Rp 12,000");
           System.out.println("5. Toast - Rp 10,000");
           System.out.println("6. Fried Noodles - Rp 18,000");
           System.out.println("================================");
           System.out.println("Please choose the menu you would like.");
       }

       public static void main(String[] args) {
           Scanner sc = new Scanner(System.in);

           System.out.print("Enter customer name: ");
           String name = sc.nextLine();
           System.out.print("Are you a member (y/n)? ");
           boolean isMember = sc.nextLine().equalsIgnoreCase("y");
           System.out.print("Enter visit hour (0-23): ");
           int visitHour = sc.nextInt();

           Menu(name, isMember, visitHour);
           sc.close();
       }
   }
   ```
   * **Sample Output (Input: `Budi`, `y`, `15`):**
     ```text
     Welcome, Budi!
     You are a member, enjoy 10% off every purchase!
     Happy Hour! 20% discount on all drinks
     ===== CAFE RESTAURANT MENU =====
     1. Black Coffee - Rp 15,000
     2. Cappuccino - Rp 20,000
     3. Latte - Rp 22,000
     4. Teh Tarik - Rp 12,000
     5. Toast - Rp 10,000
     6. Fried Noodles - Rp 18,000
     ================================
     Please choose the menu you would like.
     ```

5. **Analyze the `changeName` snippet:**
   * **Output:**
     ```text
     Inside the function: Guest
     In main: Andi
     ```
   * **Explanation:** Java uses **pass-by-value**. When `changeName(name)` is called, a copy of the reference value pointing to `"Andi"` is passed to the parameter `name`. Reassigning `name = "Guest"` inside `changeName()` only points the local parameter variable to a new `String` object (`"Guest"`), leaving the original `name` variable in `main` untouched. Therefore, a parameter is **not** the same variable as the variable in `main`; it is an independent local variable scoped strictly to its own function.

---

### 2.3 Experiment 3: Creating a Function with a Return Value

```java code
import java.util.Scanner;

public class Cafe06 {
    public static void Menu(String customerName, boolean isMember) {
        System.out.println("Welcome, " + customerName + "!");
        if (isMember) {
            System.out.println("You are a member, enjoy 10% off every purchase!");
        }
        System.out.println("===== CAFE RESTAURANT MENU =====");
        System.out.println("1. Black Coffee Rp 15,000");
        System.out.println("2. Cappuccino Rp 20,000");
        System.out.println("3. Latte Rp 22,000");
        System.out.println("4. Teh Tarik Rp 12,000");
        System.out.println("5. Toast Rp 10,000");
        System.out.println("6. Fried Noodles Rp 18,000");
        System.out.println("================================");
        System.out.println("Please choose the menu you would like.");
    }

    public static int calculateTotalPriceAttendanceNo(int menuChoice, int itemCount) {
        int[] itemPrices = {15000, 20000, 22000, 12000, 10000, 18000};
        int totalPrice = itemPrices[menuChoice - 1] * itemCount;
        return totalPrice;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        Menu("Andi", true);

        System.out.print("\nEnter the menu number you want to order: ");
        int menuChoice = sc.nextInt();
        System.out.print("Enter the number of items you want to order: ");
        int itemCount = sc.nextInt();

        int totalPayment = calculateTotalPriceAttendanceNo(menuChoice, itemCount);
        System.out.println("Total price for your order: Rp" + totalPayment);

        sc.close();
    }
}
```
![Output](/cafevisitors.png)

#### Questions & Answers
1. **State the return type and parameters of `calculateTotalPrice06`, compare it with `Menu()`, and explain when a function needs a return value.**
   * **Return Type:** `int` (returns the computed total cost in Rupiah).
   * **Parameters:**
     * `int menuChoice`: Selects which item from the `itemPrices` array (`menuChoice - 1`) to price.
     * `int itemCount`: Multiplies the selected unit price by the quantity ordered.
   * **Comparison with `Menu()`:** `Menu()` has a `void` return type because its sole job is printing text to the console, whereas `calculateTotalPrice06` computes a numeric result needed by `main` for further display or discount calculation.
   * **When to Return vs. `void`:** A function needs a return value when the caller requires the computed output for subsequent logic, storage, or calculations. Use `void` when the function only performs an action (such as printing output) and produces no data for the caller.

2. **Compare calling `calculateTotal06` without storing its return value vs. deleting `return totalPrice;`:**
   * **Calling without storing return value:** Compiles and runs without error; the returned integer is simply ignored/discarded by `main`.
   * **Deleting `return totalPrice;`:** Causes a **compile-time error**: `missing return statement`.
   * **Conclusion:** Any non-`void` function is strictly required by the compiler to execute a `return` statement yielding a compatible data type along every possible execution path, whereas the caller is optional in whether it captures that returned value.

3. **What happens when entering menu number `7` or `0`? Why does it occur?**
   * **Error:** `java.lang.ArrayIndexOutOfBoundsException` (Runtime Error).
   * **Cause:** `itemPrices` has 6 elements (valid indices `0` through `5`). Entering `7` attempts to access `itemPrices[6]`, and entering `0` attempts to access `itemPrices[-1]`, both of which are outside valid array bounds.

4. **Complete Enhanced Implementation (Multi-item loop, validation for 1–6, and `calculateDiscount`):**
   ```java
   package Jobsheet12;

   import java.util.Scanner;

   public class Cafe06 {
       public static void Menu(String customerName, boolean isMember) {
           System.out.println("Welcome, " + customerName + "!");
           if (isMember) {
               System.out.println("You are a member, enjoy 10% off every purchase!");
           }
           System.out.println("===== CAFE RESTAURANT MENU =====");
           System.out.println("1. Black Coffee - Rp 15,000");
           System.out.println("2. Cappuccino - Rp 20,000");
           System.out.println("3. Latte - Rp 22,000");
           System.out.println("4. Teh Tarik - Rp 12,000");
           System.out.println("5. Toast - Rp 10,000");
           System.out.println("6. Fried Noodles - Rp 18,000");
           System.out.println("================================");
           System.out.println("Please choose the menu you would like.");
       }

       public static int calculateTotalPriceAttendanceNo(int menuChoice, int itemCount) {
           int[] itemPrices = {15000, 20000, 22000, 12000, 10000, 18000};
           int totalPrice = itemPrices[menuChoice - 1] * itemCount;
           return totalPrice;
       }

       public static int calculateDiscount(int total, String promoCode, boolean isMember) {
           int promoDiscount = 0;

           if (promoCode.equals("DISCOUNT50")) {
               promoDiscount = total * 50 / 100;
           } else if (promoCode.equals("DISCOUNT30")) {
               promoDiscount = total * 30 / 100;
           } else if (!promoCode.equalsIgnoreCase("NONE") && !promoCode.isEmpty()) {
               System.out.println("Invalid promo code");
           }

           int memberDiscount = isMember ? (total * 10 / 100) : 0;
           return promoDiscount + memberDiscount;
       }

       public static void main(String[] args) {
           Scanner sc = new Scanner(System.in);
           boolean isMember = true;
           Menu("Andi", isMember);

           int grandTotal = 0;
           String orderMore;

           do {
               System.out.print("\nEnter the menu number you want to order (1-6): ");
               int menuChoice = sc.nextInt();

               if (menuChoice < 1 || menuChoice > 6) {
                   System.out.println("Menu not available");
               } else {
                   System.out.print("Enter the number of items you want to order: ");
                   int itemCount = sc.nextInt();
                   grandTotal += calculateTotalPriceAttendanceNo(menuChoice, itemCount);
               }

               System.out.print("Do you want to order another item (y/n)? ");
               orderMore = sc.next();
           } while (orderMore.equalsIgnoreCase("y"));

           System.out.print("Enter promo code (or NONE): ");
           String promoCode = sc.next();

           int totalDiscount = calculateDiscount(grandTotal, promoCode, isMember);
           int finalPayment = grandTotal - totalDiscount;

           System.out.println("\nTotal price: Rp" + grandTotal);
           System.out.println("Discount amount: Rp" + totalDiscount);
           System.out.println("Total to be paid: Rp" + finalPayment);

           sc.close();
       }
   }
   ```

---

### 2.4 Experiment 4: Varargs Functions

#### Implementation (`CafeVisitors06.java`)
```java
package Jobsheet12;

public class CafeVisitors06 {
    static void listVisitors(int tableNumber, String... visitorNames) {
        System.out.println("Table " + tableNumber + " - Visitor Name List:");
        for (String name : visitorNames) {
            System.out.println("- " + name);
        }
    }

    static int calculateTotalPurchase(int... prices) {
        int total = 0;
        for (int price : prices) {
            total += price;
        }
        return total;
    }

    public static void main(String[] args) {
        listVisitors(1, "Ali", "Budi", "Citra");
        listVisitors(2, "Andi");
        listVisitors(3, "Doni", "Eti", "Fahmi", "Galih");

        System.out.println("Purchase 1 item: Rp" + calculateTotalPurchase(15000));
        System.out.println("Purchase 3 items: Rp" + calculateTotalPurchase(15000, 20000, 12000));
        System.out.println("Purchase 5 items: Rp" + calculateTotalPurchase(15000, 20000, 22000, 10000, 18000));
    }
}
```
![Output](/calculate.png)

#### Questions & Answers
1. **Explain `String... visitorNames`, how many arguments can be passed, and what happens when calling `listVisitors()` with no arguments.**
   * **Meaning:** `String... visitorNames` is a **variable-length argument (varargs)** parameter, allowing zero or more `String` arguments to be passed, which Java automatically packages into a `String[]` array inside the method.
   * **Empty Call `listVisitors()`:** It produces **no compile-time or runtime error**. The program runs normally with `visitorNames.length == 0`, printing only `"Visitor Name List:"` without entering the loop.

2. **Relationship between a varargs parameter and an array (via `for-each` loop and passing `String[] guests`):**
   * **Conclusion:** Internally, Java compiles a varargs parameter (`T...`) directly into a single-dimensional array (`T[]`). Therefore, it supports all standard array operations (`.length`, indexing, enhanced `for-each` loops) and directly accepts a pre-existing array (`listVisitors(guests)`).

3. **Compile results for `(String... visitorNames, int tableNumber)` and `(String... visitorNames, int... tableNumber)`, and two rules for varargs:**
   * **Compile Result:** Both declarations fail to compile with `varargs parameter must be the last parameter`.
   * **Two Rules for Writing Varargs in Java:**
     1. A method can have **at most one** varargs parameter.
     2. The varargs parameter **must be the final (rightmost) parameter** in the method's parameter list.

4. **`calculateTotalPurchase(int... prices)`:** Implemented in `CafeVisitorsAttendanceNo.java` above and tested with 1, 3, and 5 arguments.

---

### 2.5 Experiment 5: Writing Programs with Functions versus Without Functions

#### Complete Implementation with `calculateCuboidSurfaceArea` (`CuboidCalculator.java`)
```java
package Jobsheet12;

import java.util.Scanner;

public class CuboidCalculator06 {
    static int calculateArea(int length, int width) {
        int area = length * width;
        return area;
    }

    static int calculateVolume(int height, int a, int b) {
        int volume = calculateArea(a, b) * height;
        return volume;
    }

    static int calculateCuboidSurfaceArea(int length, int width, int height) {
        int surfaceArea = 2 * (calculateArea(length, width)
                + calculateArea(length, height)
                + calculateArea(width, height));
        return surfaceArea;
    }

    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        for (int i = 1; i <= 3; i++) {
            System.out.println("=== Cuboid " + i + " ===");
            System.out.print("Enter the length: ");
            int length = input.nextInt();
            System.out.print("Enter the width: ");
            int width = input.nextInt();
            System.out.print("Enter the height: ");
            int height = input.nextInt();
```
![Output](/Cuboidcalcu.png)

#### Questions & Answers
1. **Compare outputs for `length = 4`, `width = 3`, `height = 5` and trace execution order in the function version.**
   * **Output Comparison:** Both versions produce the exact same output: rectangle area = `12`, cuboid volume = `60`.
   * **Execution Order (With Functions):**
     1. `main` starts and reads `length = 4`, `width = 3`, `height = 5` via `Scanner`.
     2. `main` calls `calculateArea(4, 3)` → computes `4 * 3 = 12` → returns `12` to `area` in `main` → prints `12`.
     3. `main` calls `calculateVolume(5, 4, 3)`.
     4. Inside `calculateVolume`, it pauses and calls `calculateArea(4, 3)` → returns `12` → multiplies `12 * 5 = 60` → returns `60` to `volume` in `main` → prints `60`.
     5. `input.close()` executes and `main` ends.

2. **Trace `FunctionTrace` without running it:**
   * **Output:**
     ```text
     8 6 4 2 
     3 1 
     ```
   * **Order of Function Calls (Lines 18–21):**
     * **Line 18:** `multiplyByTwo(3)` runs first, returning `6`, which is stored in `a` (`a = 6`).
     * **Line 19:** Inner call `multiplyByTwo(1)` runs first and returns `2`; then outer call `add(6, 2)` runs and returns `8`, stored in `b` (`b = 8`).
     * **Line 20:** `display(8)` runs, printing `8 6 4 2 ` followed by a newline.
     * **Line 21:** Inner call `add(8, -6)` runs first and returns `2`; `2 + 1` evaluates to `3`; outer call `display(3)` runs, printing `3 1 ` followed by a newline.

3. **What happens if `calculateVolume(height, length, width)` is changed to `calculateVolume(length, width, height)`?**
   * **Is the result different? Why?** For volume (`a * b * height`), multiplication is commutative, so the numerical product happens to remain the same, **but** conceptually `length` is mapped to `height` and `height` is mapped to `b`, breaking semantic correctness.
   * **Example where swapping arguments produces a wrong result:** `subtract(int a, int b)` returning `a - b` (`subtract(10, 3)` returns `7`, whereas `subtract(3, 10)` returns `-7`), or `calculateRectanglePerimeter` vs. `triangleArea(double base, double height)` if combined with unequal scaling.
   * **Can the compiler detect it?** **No**, because all three arguments have the same `int` data type. Unlike `Menu(true, "Andi")` in Experiment 2—where `boolean` and `String` are incompatible types—the compiler cannot detect semantic argument swaps when parameter types are identical.

4. **Comparison for calculating 3 cuboids:**
   * **Conclusion:** The **version with functions** is significantly more concise and easier to maintain. Without functions, the surface area and volume formulas must be duplicated three times; if a formula has a bug, you must fix it in three separate places. With functions, each formula exists in one single method, so fixing a bug or updating logic requires changing only one line.

---

## 3. Assignment

### Assignment 1A: Solid Geometry — Odd Attendance Number (`CylinderCone06.java`)
```java
package Jobsheet12;

import java.util.Scanner;

public class CylinderCone06 {
    static double circleArea(double r) {
        return Math.PI * r * r;
    }

    static double cylinderVolume(double r, double h) {
        return circleArea(r) * h;
    }

    static double cylinderSurfaceArea(double r, double h) {
        return (2 * circleArea(r)) + (2 * Math.PI * r * h);
    }

    static double coneVolume(double r, double h) {
        return cylinderVolume(r, h) / 3.0;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int choice;

        do {
            System.out.println("\n=== CYLINDER & CONE CALCULATOR ===");
            System.out.println("1. Circle Area");
            System.out.println("2. Cylinder Volume");
            System.out.println("3. Cylinder Surface Area");
            System.out.println("4. Cone Volume");
            System.out.println("0. Exit");
            System.out.print("Choose an option: ");
            choice = sc.nextInt();

            if (choice >= 1 && choice <= 4) {
                System.out.print("Enter radius (r): ");
                double r = sc.nextDouble();
                double h = 0;
                if (choice != 1) {
                    System.out.print("Enter height (h): ");
                    h = sc.nextDouble();
                }

                switch (choice) {
                    case 1 -> System.out.printf("Circle Area: %.2f%n", circleArea(r));
                    case 2 -> System.out.printf("Cylinder Volume: %.2f%n", cylinderVolume(r, h));
                    case 3 -> System.out.printf("Cylinder Surface Area: %.2f%n", cylinderSurfaceArea(r, h));
                    case 4 -> System.out.printf("Cone Volume: %.2f%n", coneVolume(r, h));
                }
            } else if (choice != 0) {
                System.out.println("Invalid option!");
            }
        } while (choice != 0);

        sc.close();
    }
}
```
![Output](/CylinderCone.png)

### Assignment 1B: Solid Geometry — Even Attendance Number (`CubePyramid06.java`)
```java
package Jobsheet12;

import java.util.Scanner;

public class CubePyramid06 {
    static int squareArea(int s) {
        return s * s;
    }

    static int cubeVolume(int s) {
        return s * s * s;
    }

    static int cubeSurfaceArea(int s) {
        return 6 * squareArea(s);
    }

    static double squarePyramidVolume(int s, int h) {
        return (squareArea(s) * h) / 3.0;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int choice;

        do {
            System.out.println("\n=== CUBE & SQUARE PYRAMID CALCULATOR ===");
            System.out.println("1. Square Area");
            System.out.println("2. Cube Volume");
            System.out.println("3. Cube Surface Area");
            System.out.println("4. Square Pyramid Volume");
            System.out.println("0. Exit");
            System.out.print("Choose an option: ");
            choice = sc.nextInt();

            if (choice >= 1 && choice <= 4) {
                System.out.print("Enter side length (s): ");
                int s = sc.nextInt();

                switch (choice) {
                    case 1 -> System.out.println("Square Area: " + squareArea(s));
                    case 2 -> System.out.println("Cube Volume: " + cubeVolume(s));
                    case 3 -> System.out.println("Cube Surface Area: " + cubeSurfaceArea(s));
                    case 4 -> {
                        System.out.print("Enter pyramid height (h): ");
                        int h = sc.nextInt();
                        System.out.printf("Square Pyramid Volume: %.2f%n", squarePyramidVolume(s, h));
                    }
                }
            } else if (choice != 0) {
                System.out.println("Invalid option!");
            }
        } while (choice != 0);

        sc.close();
    }
}
```
![Output](/CubePyramid.png)

---

### Assignment 2: Waste Bank Program (`WasteBank06.java`)
```java
package Jobsheet12;

import java.util.Scanner;

public class WasteBankA06 {
    static double[] inputDeposits(int n, Scanner sc) {
        double[] deposits = new double[n];
        for (int i = 0; i < n; i++) {
            System.out.print("Enter deposit weight for Customer " + (i + 1) + " (kg): ");
            deposits[i] = sc.nextDouble();
        }
        return deposits;
    }

    static void displayDeposits(double[] deposits) {
        System.out.println("\n=== CUSTOMER WASTE DEPOSITS ===");
        for (int i = 0; i < deposits.length; i++) {
            System.out.printf("Customer %d: %.2f kg%n", (i + 1), deposits[i]);
        }
    }

    static double totalDeposits(double[] deposits) {
        double total = 0;
        for (double weight : deposits) {
            total += weight;
        }
        return total;
    }

    static double calculateBalance(double weightKg, double pricePerKg) {
        return weightKg * pricePerKg;
    }

    static int topDepositor(double[] deposits) {
        int topIndex = 0;
        for (int i = 1; i < deposits.length; i++) {
            if (deposits[i] > deposits[topIndex]) {
                topIndex = i;
            }
        }
        return topIndex;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        final double PRICE_PER_KG = 3000.0;

        System.out.print("Enter the number of customers (N): ");
        int n = sc.nextInt();

        double[] deposits = inputDeposits(n, sc);
        displayDeposits(deposits);

        System.out.println("\n=== CUSTOMER BALANCES (Rp3,000/kg) ===");
        for (int i = 0; i < deposits.length; i++) {
            double balance = calculateBalance(deposits[i], PRICE_PER_KG);
            System.out.printf("Customer %d Balance: Rp%,.2f%n", (i + 1), balance);
        }

        double totalWeight = totalDeposits(deposits);
        int topIdx = topDepositor(deposits);

        System.out.printf("\nTotal Waste Deposited: %.2f kg%n", totalWeight);
        System.out.printf("Top Depositor: Customer %d (%.2f kg)%n", (topIdx + 1), deposits[topIdx]);

        sc.close();
    }
}
```
![Output](/wastebank.png)

---

### Assignment 3A: Laundry Summary Fixed 4 Services & 6 Days (`LaundrySummaryAttendanceNo.java`)
```java
package Jobsheet12;

import java.util.Scanner;

public class LaundrySummary06 {
    static void inputData(int[][] data, String[] services, String[] days, Scanner sc) {
        for (int i = 0; i < services.length; i++) {
            System.out.println("Input weights (kg) for " + services[i] + ":");
            for (int j = 0; j < days.length; j++) {
                System.out.print("  " + days[j] + ": ");
                data[i][j] = sc.nextInt();
            }
        }
    }

    static void displayTable(int[][] data, String[] services, int[] prices, String[] days) {
        System.out.println("\n=== LAUNDRY WEIGHT SUMMARY (KG) ===");
        System.out.printf("%-14s %-10s", "Service", "Price/kg");
        for (String day : days) {
            System.out.printf("%-6s", day);
        }
        System.out.println();

        for (int i = 0; i < services.length; i++) {
            System.out.printf("%-14s Rp%-8d", services[i], prices[i]);
            for (int j = 0; j < days.length; j++) {
                System.out.printf("%-6d", data[i][j]);
            }
            System.out.println();
        }
    }

    static int totalPerService(int[][] data, int serviceIndex) {
        int total = 0;
        for (int j = 0; j < data[serviceIndex].length; j++) {
            total += data[serviceIndex][j];
        }
        return total;
    }

    static void displayTopService(int[][] data, String[] services) {
        int maxIndex = 0;
        int maxWeight = totalPerService(data, 0);

        for (int i = 1; i < services.length; i++) {
            int currentWeight = totalPerService(data, i);
            if (currentWeight > maxWeight) {
                maxWeight = currentWeight;
                maxIndex = i;
            }
        }
        System.out.println("\nHighest Weight Service: " + services[maxIndex] + " (" + maxWeight + " kg)");
    }

    static int busiestDay(int[][] data) {
        int busiestIndex = 0;
        int maxDayTotal = 0;

        for (int j = 0; j < data[0].length; j++) {
            int dayTotal = 0;
            for (int i = 0; i < data.length; i++) {
                dayTotal += data[i][j];
            }
            if (j == 0 || dayTotal > maxDayTotal) {
                maxDayTotal = dayTotal;
                busiestIndex = j;
            }
        }
        return busiestIndex;
    }

    static void displayIncome(int[][] data, String[] services, int[] prices) {
        System.out.println("\n=== INCOME SUMMARY ===");
        long grandIncome = 0;
        for (int i = 0; i < services.length; i++) {
            long serviceIncome = (long) totalPerService(data, i) * prices[i];
            grandIncome += serviceIncome;
            System.out.printf("%-14s: Rp%,d%n", services[i], serviceIncome);
        }
        System.out.printf("Total 6-Day Income: Rp%,d%n", grandIncome);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String[] services = {"Wash & Dry", "Wash & Iron", "Iron Only", "Express"};
        int[] prices = {6000, 8000, 5000, 12000};
        String[] days = {"Mon", "Tue", "Wed", "Thu", "Fri", "Sat"};
        int[][] data = new int[services.length][days.length];

        inputData(data, services, days, sc);
        displayTable(data, services, prices, days);
        displayTopService(data, services);

        int busiestIdx = busiestDay(data);
        System.out.println("Busiest Day: " + days[busiestIdx]);

        displayIncome(data, services, prices);
        sc.close();
    }
}
```
![Output](/laundy.png)

### Assignment 3B: Dynamic Laundry Summary (`LaundrySummaryDynamic06.java`)
```java
package Jobsheet12;

import java.util.Scanner;

public class LaundrySummaryDynamic {
    static void inputData(int[][] data, String[] services, Scanner sc) {
        for (int i = 0; i < services.length; i++) {
            System.out.println("Input weights (kg) for " + services[i] + ":");
            for (int j = 0; j < data[i].length; j++) {
                System.out.print("  Day " + (j + 1) + ": ");
                data[i][j] = sc.nextInt();
            }
        }
    }

    static void displayTable(int[][] data, String[] services, int[] prices, int numDays) {
        System.out.println("\n=== LAUNDRY WEIGHT SUMMARY (KG) ===");
        System.out.printf("%-16s %-12s", "Service", "Price/kg");
        for (int j = 0; j < numDays; j++) {
            System.out.printf("%-8s", "Day " + (j + 1));
        }
        System.out.println();

        for (int i = 0; i < services.length; i++) {
            System.out.printf("%-16s Rp%-10d", services[i], prices[i]);
            for (int j = 0; j < numDays; j++) {
                System.out.printf("%-8d", data[i][j]);
            }
            System.out.println();
        }
    }

    static int totalPerService(int[][] data, int serviceIndex) {
        int total = 0;
        for (int j = 0; j < data[serviceIndex].length; j++) {
            total += data[serviceIndex][j];
        }
        return total;
    }

    static void displayTopService(int[][] data, String[] services) {
        int maxIndex = 0;
        int maxWeight = totalPerService(data, 0);

        for (int i = 1; i < services.length; i++) {
            int currentWeight = totalPerService(data, i);
            if (currentWeight > maxWeight) {
                maxWeight = currentWeight;
                maxIndex = i;
            }
        }
        System.out.println("\nHighest Weight Service: " + services[maxIndex] + " (" + maxWeight + " kg)");
    }

    static int busiestDay(int[][] data) {
        int busiestIndex = 0;
        int maxDayTotal = 0;

        for (int j = 0; j < data[0].length; j++) {
            int dayTotal = 0;
            for (int i = 0; i < data.length; i++) {
                dayTotal += data[i][j];
            }
            if (j == 0 || dayTotal > maxDayTotal) {
                maxDayTotal = dayTotal;
                busiestIndex = j;
            }
        }
        return busiestIndex;
    }

    static void displayIncome(int[][] data, String[] services, int[] prices, int numDays) {
        System.out.println("\n=== INCOME SUMMARY ===");
        long grandIncome = 0;
        for (int i = 0; i < services.length; i++) {
            long serviceIncome = (long) totalPerService(data, i) * prices[i];
            grandIncome += serviceIncome;
            System.out.printf("%-16s: Rp%,d%n", services[i], serviceIncome);
        }
        System.out.printf("Total %d-Day Income: Rp%,d%n", numDays, grandIncome);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of services: ");
        int numServices = sc.nextInt();
        System.out.print("Enter number of days: ");
        int numDays = sc.nextInt();
        sc.nextLine(); // consume newline

        String[] services = new String[numServices];
        int[] prices = new int[numServices];
        int[][] data = new int[numServices][numDays];

        for (int i = 0; i < numServices; i++) {
            System.out.print("Enter name for service " + (i + 1) + ": ");
            services[i] = sc.nextLine();
            System.out.print("Enter price/kg for " + services[i] + ": ");
            prices[i] = sc.nextInt();
            sc.nextLine(); // consume newline
        }

        inputData(data, services, sc);
        displayTable(data, services, prices, numDays);
        displayTopService(data, services);

        int busiestIdx = busiestDay(data);
        System.out.println("Busiest Day: Day " + (busiestIdx + 1));

        displayIncome(data, services, prices, numDays);
        sc.close();
    }
}
```
![Output](/LaundrySummaryDynamic.png)

## 3: Conclusion

Completing Jobsheet 12 demonstrates how modularizing Java programs with static functions improves code structure, reusability, and maintainability compared to writing repetitive logic inline. Through the experiments and assignments, it is clear that parameterless functions are ideal for fixed tasks, whereas parameterized functions (`String`, `boolean`, `int`) enable dynamic, context-aware behavior while protecting caller variables through Java's pass-by-value mechanism. Furthermore, returning typed values (`int`, `double`, `int[]`, `double[]`) allows functions to pass computed results back to `main` for validation or further calculation, while `void` functions handle direct output actions cleanly. Finally, utilizing `varargs` (`...`) simplifies handling variable numbers of inputs, and composing reusable helper functions alongside one- and two-dimensional arrays makes complex workflows—such as menu ordering, geometric calculations, waste bank tracking, and laundry summaries—far more concise, readable, and easier to maintain.
