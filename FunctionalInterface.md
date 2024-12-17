## Overview

1. **定义**
   - `FunctionalInterface`是一个Java 8引入的概念。它是一个只包含一个抽象方法的接口，被称为函数式接口。这样的接口可以用Lambda表达式来实例化。例如：
   ```java
   @FunctionalInterface
   interface MyFunction {
       int apply(int x, int y);
   }
   ```
   - 上面定义的`MyFunction`接口就是一个函数式接口，它只有一个抽象方法`apply`。`@FunctionalInterface`注解是可选的，但它用于明确地声明该接口是一个函数式接口。如果一个接口被标记为`@FunctionalInterface`，但实际上包含了不止一个抽象方法，编译器会报错。

2. **用途**
   - **作为方法参数**：函数式接口可以作为方法的参数，使得方法能够接收不同的行为作为参数。例如，`java.util.Arrays.sort`方法可以接收一个`Comparator`接口作为参数，用于指定数组元素的排序规则。`Comparator`就是一个函数式接口，它有一个抽象方法`compare`。
   ```java
   import java.util.Arrays;
   import java.util.Comparator;

   public class Main {
       public static void main(String[] args) {
           Integer[] numbers = {3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5};
           // 使用Lambda表达式作为Comparator接口的实现
           Arrays.sort(numbers, (a, b) -> a - b);
           for (int num : numbers) {
               System.out.print(num + " ");
           }
       }
   }
   ```
   - 在这个例子中，`(a, b) -> a - b`是一个Lambda表达式，它实现了`Comparator`接口的`compare`方法，用于对整数数组进行升序排序。
   - **作为返回值类型**：函数式接口也可以作为方法的返回值类型，使得方法能够返回不同的行为。例如，`java.util.function.Supplier`是一个函数式接口，它有一个抽象方法`get`，用于返回一个值。可以编写一个方法，该方法返回一个`Supplier`接口的实现，用于生成不同类型的值。
   ```java
   import java.util.function.Supplier;

   public class Main {
       public static Supplier<String> getMessageSupplier() {
           return () -> "Hello, World!";
       }

       public static void main(String[] args) {
           Supplier<String> supplier = getMessageSupplier();
           System.out.println(supplier.get());
       }
   }
   ```
   - 在这个例子中，`getMessageSupplier`方法返回一个`Supplier`接口的实现（通过Lambda表达式`() -> "Hello, World!"`），`main`方法调用`supplier.get()`来获取并打印生成的值。

3. **Java中的内置函数式接口**
   - **`Consumer`**：表示接受一个输入参数并且没有返回值的操作。例如：
   ```java
   import java.util.ArrayList;
   import java.util.List;
   import java.util.function.Consumer;

   public class Main {
       public static void main(String[] args) {
           List<Integer> numbers = new ArrayList<>();
           numbers.add(1);
           numbers.add(2);
           numbers.add(3);
           Consumer<Integer> printer = num -> System.out.print(num + " ");
           numbers.forEach(printer);
       }
   }
   ```
   - 这里`Consumer`接口的抽象方法`accept`被Lambda表达式`num -> System.out.print(num + " ")`实现，用于遍历列表并打印每个元素。
   - **`Function`**：表示接受一个输入参数并返回一个结果的操作。例如：
   ```java
   import java.util.function.Function;

   public class Main {
       public static void main(String[] args) {
           Function<Integer, Integer> square = x -> x * x;
           System.out.println(square.apply(5));
       }
   }
   ```
   - 其中`Function`接口的抽象方法`apply`被Lambda表达式`x -> x*x`实现，用于计算一个整数的平方。
   - **`Predicate`**：表示一个输入参数并返回一个布尔值的操作，用于判断条件。例如：
   ```java
   import java.util.ArrayList;
   import java.util.List;
   import java.util.function.Predicate;

   public class Main {
       public static void main(String[] args) {
           List<Integer> numbers = new ArrayList<>();
           numbers.add(1);
           numbers.add(2);
           numbers.add(3);
           numbers.add(4);
           numbers.add(5);
           Predicate<Integer> isEven = x -> x % 2 == 0;
           List<Integer> evenNumbers = new ArrayList<>();
           for (Integer num : numbers) {
               if (isEven.test(num)) {
                   evenNumbers.add(num);
               }
           }
           System.out.println(evenNumbers);
       }
   }
   ```
   - 这里`Predicate`接口的抽象方法`test`被Lambda表达式`x -> x % 2 ==0`实现，用于筛选出列表中的偶数。