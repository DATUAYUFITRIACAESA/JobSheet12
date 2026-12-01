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

#### Implementation (`CafeAttendanceNo.java`)
```java
package Jobsheet12;

public class CafeAttendanceNo {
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

#### Implementation (`CafeAttendanceNo.java`)
```java
package Jobsheet12;

public class CafeAttendanceNo {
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

#### Questions & Answers
1. **State the return type and parameters of `calculateTotalPriceAttendanceNo`, compare it with `Menu()`, and explain when a function needs a return value.**
   * **Return Type:** `int` (returns the computed total cost in Rupiah).
   * **Parameters:**
     * `int menuChoice`: Selects which item from the `itemPrices` array (`menuChoice - 1`) to price.
     * `int itemCount`: Multiplies the selected unit price by the quantity ordered.
   * **Comparison with `Menu()`:** `Menu()` has a `void` return type because its sole job is printing text to the console, whereas `calculateTotalPriceAttendanceNo` computes a numeric result needed by `main` for further display or discount calculation.
   * **When to Return vs. `void`:** A function needs a return value when the caller requires the computed output for subsequent logic, storage, or calculations. Use `void` when the function only performs an action (such as printing output) and produces no data for the caller.

2. **Compare calling `calculateTotalPriceAttendanceNo` without storing its return value vs. deleting `return totalPrice;`:**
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

   public class CafeAttendanceNo {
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

#### Implementation (`CafeVisitorsAttendanceNo.java`)
```java
package Jobsheet12;

public class CafeVisitorsAttendanceNo {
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

#### Complete Implementation with `calculateCuboidSurfaceArea` (`CuboidCalculatorAttendanceNo.java`)
```java
package Jobsheet12;

import java.util.Scanner;

public class CuboidCalculatorAttendanceNo {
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


## 3: Conclusion

Completing Jobsheet 12 demonstrates how modularizing Java programs with static functions improves code structure, reusability, and maintainability compared to writing repetitive logic inline. Through the experiments and assignments, it is clear that parameterless functions are ideal for fixed tasks, whereas parameterized functions (`String`, `boolean`, `int`) enable dynamic, context-aware behavior while protecting caller variables through Java's pass-by-value mechanism. Furthermore, returning typed values (`int`, `double`, `int[]`, `double[]`) allows functions to pass computed results back to `main` for validation or further calculation, while `void` functions handle direct output actions cleanly. Finally, utilizing `varargs` (`...`) simplifies handling variable numbers of inputs, and composing reusable helper functions alongside one- and two-dimensional arrays makes complex workflows—such as menu ordering, geometric calculations, waste bank tracking, and laundry summaries—far more concise, readable, and easier to maintain.
