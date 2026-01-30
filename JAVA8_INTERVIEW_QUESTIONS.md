# Java 8 Interview Coding Questions
## Practice Problems with Solutions

---

## Table of Contents
- [Questions](#questions)
  - [Stream API Questions](#stream-api-questions)
  - [Lambda & Functional Interface Questions](#lambda--functional-interface-questions)
  - [Optional Questions](#optional-questions)
  - [Collectors Questions](#collectors-questions)
  - [Date/Time API Questions](#datetime-api-questions)
  - [Method Reference Questions](#method-reference-questions)
- [Solutions](#solutions)

---

# Questions

## Stream API Questions

### Q1. Find Second Highest Number
Given a list of integers, find the second highest number using streams.
```java
List<Integer> numbers = Arrays.asList(5, 9, 11, 2, 8, 21, 1);
// Expected output: 11
```

---

### Q2. Find Duplicate Elements
Given a list of integers, find all duplicate elements.
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 2, 4, 1, 5, 6, 5);
// Expected output: [1, 2, 5]
```

---

### Q3. Find First Non-Repeated Character
Given a string, find the first non-repeated character using streams.
```java
String input = "java programming";
// Expected output: 'j'
```

---

### Q4. Find Frequency of Each Character
Given a string, find the frequency of each character using streams.
```java
String input = "programming";
// Expected output: {p=1, r=2, o=1, g=2, a=1, m=2, i=1, n=1}
```

---

### Q5. Sort List of Strings by Length
Sort a list of strings by their length, then alphabetically for same length.
```java
List<String> words = Arrays.asList("apple", "pie", "cat", "dog", "banana");
// Expected output: [cat, dog, pie, apple, banana]
```

---

### Q6. Find Sum of Squares of Even Numbers
Given a list of integers, find the sum of squares of all even numbers.
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
// Expected output: 220 (4 + 16 + 36 + 64 + 100)
```

---

### Q7. Partition Numbers into Odd and Even
Partition a list of integers into odd and even numbers.
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
// Expected output: {false=[1, 3, 5, 7, 9], true=[2, 4, 6, 8, 10]}
```

---

### Q8. Find Longest String
Find the longest string in a list.
```java
List<String> words = Arrays.asList("java", "python", "c", "javascript", "go");
// Expected output: "javascript"
```

---

### Q9. Flatten Nested Lists
Given a list of lists, flatten it into a single list.
```java
List<List<Integer>> nestedList = Arrays.asList(
    Arrays.asList(1, 2, 3),
    Arrays.asList(4, 5),
    Arrays.asList(6, 7, 8, 9)
);
// Expected output: [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

---

### Q10. Find Average of Numbers
Find the average of a list of integers using streams.
```java
List<Integer> numbers = Arrays.asList(10, 20, 30, 40, 50);
// Expected output: 30.0
```

---

### Q11. Count Words Starting with Specific Letter
Count how many words start with a specific letter.
```java
List<String> words = Arrays.asList("apple", "banana", "apricot", "cherry", "avocado");
char letter = 'a';
// Expected output: 3
```

---

### Q12. Remove Duplicates and Sort
Remove duplicates from a list and return sorted result.
```java
List<Integer> numbers = Arrays.asList(5, 3, 1, 2, 3, 5, 4, 1);
// Expected output: [1, 2, 3, 4, 5]
```

---

### Q13. Find Most Frequent Element
Find the most frequent element in a list.
```java
List<String> items = Arrays.asList("apple", "banana", "apple", "orange", "banana", "apple");
// Expected output: "apple"
```

---

### Q14. Merge and Sort Two Lists
Merge two sorted lists into one sorted list without duplicates.
```java
List<Integer> list1 = Arrays.asList(1, 3, 5, 7);
List<Integer> list2 = Arrays.asList(2, 3, 6, 8);
// Expected output: [1, 2, 3, 5, 6, 7, 8]
```

---

### Q15. Find Kth Largest Element
Find the Kth largest element in a list.
```java
List<Integer> numbers = Arrays.asList(3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5);
int k = 3;
// Expected output: 5
```

---

## Lambda & Functional Interface Questions

### Q16. Implement Custom Functional Interface
Create a functional interface `StringOperation` that takes two strings and returns a string. Implement concatenation, comparison by length.
```java
// Define the interface and implement operations using lambda
```

---

### Q17. Sort List of Objects Using Multiple Fields
Given a list of Employee objects, sort by department, then by salary (descending).
```java
class Employee {
    String name;
    String department;
    double salary;
    // constructor, getters
}

List<Employee> employees = Arrays.asList(
    new Employee("John", "IT", 60000),
    new Employee("Jane", "HR", 50000),
    new Employee("Bob", "IT", 70000),
    new Employee("Alice", "HR", 55000)
);
// Expected: IT employees first (sorted by salary desc), then HR employees
```

---

### Q18. Filter and Transform
Given a list of integers, filter out negatives, double each value, and collect to list.
```java
List<Integer> numbers = Arrays.asList(-3, -2, 0, 2, 4, -5, 6);
// Expected output: [0, 4, 8, 12]
```

---

### Q19. Predicate Chaining
Create predicates for: isEven, isPositive, isGreaterThan10. Chain them to filter numbers.
```java
List<Integer> numbers = Arrays.asList(-10, 5, 12, 8, 20, 15, -4, 22);
// Find numbers that are even AND positive AND greater than 10
// Expected output: [12, 20, 22]
```

---

### Q20. BiFunction Example
Use BiFunction to calculate the power of a number.
```java
// Calculate 2^10 using BiFunction
// Expected output: 1024
```

---

## Optional Questions

### Q21. Handle Null with Optional
Given a method that might return null, use Optional to provide a default value.
```java
public String getName() {
    return null; // might return null
}
// Return "Unknown" if null
```

---

### Q22. Chain Optional Operations
Given nested objects, safely extract a value using Optional.
```java
class Company {
    Department department;
}
class Department {
    Manager manager;
}
class Manager {
    String name;
}
// Extract manager name safely, return "No Manager" if any is null
```

---

### Q23. Optional with Collections
Return the first element of a list if present, otherwise return default.
```java
List<String> names = Arrays.asList(); // empty list
// Expected output: "Default"
```

---

## Collectors Questions

### Q24. Group By and Count
Group a list of strings by their length and count occurrences.
```java
List<String> words = Arrays.asList("cat", "dog", "elephant", "rat", "lion", "tiger");
// Expected: {3=3, 4=1, 5=2, 8=1}
```

---

### Q25. Joining Strings
Join a list of strings with a delimiter, prefix, and suffix.
```java
List<String> words = Arrays.asList("Java", "Python", "C++", "Go");
// Expected: "[Java, Python, C++, Go]"
```

---

### Q26. Group By with Downstream Collector
Group employees by department and find the highest salary in each department.
```java
// Using the Employee class from Q17
// Expected: {IT=70000.0, HR=55000.0}
```

---

### Q27. Summarizing Statistics
Get statistics (count, sum, min, max, average) for a list of integers.
```java
List<Integer> numbers = Arrays.asList(10, 20, 30, 40, 50);
// Expected: count=5, sum=150, min=10, max=50, average=30.0
```

---

### Q28. toMap with Merge Function
Convert a list of strings to a map where key is the string and value is its length. Handle duplicates by keeping the first occurrence.
```java
List<String> words = Arrays.asList("apple", "bat", "cat", "dog", "elephant");
// Expected: {apple=5, bat=3, cat=3, dog=3, elephant=8}
// Handle duplicate lengths properly
```

---

## Date/Time API Questions

### Q29. Calculate Age
Given a birthdate, calculate the age in years.
```java
LocalDate birthDate = LocalDate.of(1990, 5, 15);
// Calculate age as of today
```

---

### Q30. Find Days Between Dates
Calculate the number of days between two dates.
```java
LocalDate startDate = LocalDate.of(2024, 1, 1);
LocalDate endDate = LocalDate.of(2024, 12, 31);
// Expected output: 365
```

---

### Q31. Get All Fridays in a Month
Find all Fridays in a given month and year.
```java
int year = 2024;
int month = 1; // January
// Expected output: List of dates that are Fridays
```

---

### Q32. Format and Parse Dates
Parse a string to LocalDateTime and format it back to different format.
```java
String input = "2024-01-15 10:30:00";
// Parse and format to "15-Jan-2024 10:30 AM"
```

---

## Method Reference Questions

### Q33. Convert Method Reference Types
Convert the following lambda expressions to method references:
```java
// a) list.forEach(s -> System.out.println(s));
// b) list.stream().map(s -> s.toUpperCase());
// c) list.stream().filter(s -> s.isEmpty());
// d) list.stream().sorted((s1, s2) -> s1.compareTo(s2));
```

---

### Q34. Constructor Reference
Use constructor reference to create a list of objects.
```java
List<String> names = Arrays.asList("John", "Jane", "Bob");
// Convert to List<Person> using constructor reference
class Person {
    String name;
    Person(String name) { this.name = name; }
}
```

---

### Q35. Instance Method Reference
Use instance method reference for string operations.
```java
List<String> words = Arrays.asList("  hello  ", "  world  ", "  java  ");
// Trim all strings using method reference
// Expected: ["hello", "world", "java"]
```

---

## Advanced Questions

### Q36. Parallel Stream Performance
Find the sum of first N natural numbers using parallel streams. When is parallel better?
```java
int n = 10_000_000;
// Compare sequential vs parallel stream performance
```

---

### Q37. Custom Collector
Create a custom collector that joins strings with a delimiter.
```java
List<String> words = Arrays.asList("a", "b", "c", "d");
// Expected output using custom collector: "a-b-c-d"
```

---

### Q38. Reduce Operation
Use reduce to find the product of all elements.
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
// Expected output: 120
```

---

### Q39. FlatMap with Objects
Given a list of orders where each order has multiple items, get all unique item names.
```java
class Order {
    List<Item> items;
}
class Item {
    String name;
    double price;
}
// Extract all unique item names
```

---

### Q40. Infinite Streams
Generate first 10 Fibonacci numbers using streams.
```java
// Expected output: [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

---

---

# Solutions

## Solution 1: Find Second Highest Number
```java
List<Integer> numbers = Arrays.asList(5, 9, 11, 2, 8, 21, 1);

Integer secondHighest = numbers.stream()
    .sorted(Comparator.reverseOrder())
    .distinct()
    .skip(1)
    .findFirst()
    .orElse(null);

System.out.println(secondHighest); // 11
```

---

## Solution 2: Find Duplicate Elements
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 2, 4, 1, 5, 6, 5);

Set<Integer> seen = new HashSet<>();
List<Integer> duplicates = numbers.stream()
    .filter(n -> !seen.add(n))
    .distinct()
    .collect(Collectors.toList());

System.out.println(duplicates); // [2, 1, 5]

// Alternative using groupingBy
List<Integer> duplicates2 = numbers.stream()
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()))
    .entrySet().stream()
    .filter(e -> e.getValue() > 1)
    .map(Map.Entry::getKey)
    .collect(Collectors.toList());
```

---

## Solution 3: Find First Non-Repeated Character
```java
String input = "java programming";

Character result = input.chars()
    .mapToObj(c -> (char) c)
    .filter(c -> c != ' ')
    .collect(Collectors.groupingBy(Function.identity(), LinkedHashMap::new, Collectors.counting()))
    .entrySet().stream()
    .filter(e -> e.getValue() == 1)
    .map(Map.Entry::getKey)
    .findFirst()
    .orElse(null);

System.out.println(result); // 'j'
```

---

## Solution 4: Find Frequency of Each Character
```java
String input = "programming";

Map<Character, Long> frequency = input.chars()
    .mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));

System.out.println(frequency); // {p=1, r=2, o=1, g=2, a=1, m=2, i=1, n=1}
```

---

## Solution 5: Sort List of Strings by Length
```java
List<String> words = Arrays.asList("apple", "pie", "cat", "dog", "banana");

List<String> sorted = words.stream()
    .sorted(Comparator.comparingInt(String::length)
            .thenComparing(Comparator.naturalOrder()))
    .collect(Collectors.toList());

System.out.println(sorted); // [cat, dog, pie, apple, banana]
```

---

## Solution 6: Find Sum of Squares of Even Numbers
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

int sumOfSquares = numbers.stream()
    .filter(n -> n % 2 == 0)
    .mapToInt(n -> n * n)
    .sum();

System.out.println(sumOfSquares); // 220
```

---

## Solution 7: Partition Numbers into Odd and Even
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

Map<Boolean, List<Integer>> partitioned = numbers.stream()
    .collect(Collectors.partitioningBy(n -> n % 2 == 0));

System.out.println(partitioned); 
// {false=[1, 3, 5, 7, 9], true=[2, 4, 6, 8, 10]}
```

---

## Solution 8: Find Longest String
```java
List<String> words = Arrays.asList("java", "python", "c", "javascript", "go");

String longest = words.stream()
    .max(Comparator.comparingInt(String::length))
    .orElse("");

System.out.println(longest); // "javascript"

// Alternative using reduce
String longest2 = words.stream()
    .reduce((s1, s2) -> s1.length() >= s2.length() ? s1 : s2)
    .orElse("");
```

---

## Solution 9: Flatten Nested Lists
```java
List<List<Integer>> nestedList = Arrays.asList(
    Arrays.asList(1, 2, 3),
    Arrays.asList(4, 5),
    Arrays.asList(6, 7, 8, 9)
);

List<Integer> flattened = nestedList.stream()
    .flatMap(List::stream)
    .collect(Collectors.toList());

System.out.println(flattened); // [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

---

## Solution 10: Find Average of Numbers
```java
List<Integer> numbers = Arrays.asList(10, 20, 30, 40, 50);

double average = numbers.stream()
    .mapToInt(Integer::intValue)
    .average()
    .orElse(0.0);

System.out.println(average); // 30.0

// Alternative
double average2 = numbers.stream()
    .collect(Collectors.averagingInt(Integer::intValue));
```

---

## Solution 11: Count Words Starting with Specific Letter
```java
List<String> words = Arrays.asList("apple", "banana", "apricot", "cherry", "avocado");
char letter = 'a';

long count = words.stream()
    .filter(w -> w.toLowerCase().startsWith(String.valueOf(letter)))
    .count();

System.out.println(count); // 3
```

---

## Solution 12: Remove Duplicates and Sort
```java
List<Integer> numbers = Arrays.asList(5, 3, 1, 2, 3, 5, 4, 1);

List<Integer> result = numbers.stream()
    .distinct()
    .sorted()
    .collect(Collectors.toList());

System.out.println(result); // [1, 2, 3, 4, 5]
```

---

## Solution 13: Find Most Frequent Element
```java
List<String> items = Arrays.asList("apple", "banana", "apple", "orange", "banana", "apple");

String mostFrequent = items.stream()
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()))
    .entrySet().stream()
    .max(Map.Entry.comparingByValue())
    .map(Map.Entry::getKey)
    .orElse(null);

System.out.println(mostFrequent); // "apple"
```

---

## Solution 14: Merge and Sort Two Lists
```java
List<Integer> list1 = Arrays.asList(1, 3, 5, 7);
List<Integer> list2 = Arrays.asList(2, 3, 6, 8);

List<Integer> merged = Stream.concat(list1.stream(), list2.stream())
    .distinct()
    .sorted()
    .collect(Collectors.toList());

System.out.println(merged); // [1, 2, 3, 5, 6, 7, 8]
```

---

## Solution 15: Find Kth Largest Element
```java
List<Integer> numbers = Arrays.asList(3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5);
int k = 3;

Integer kthLargest = numbers.stream()
    .distinct()
    .sorted(Comparator.reverseOrder())
    .skip(k - 1)
    .findFirst()
    .orElse(null);

System.out.println(kthLargest); // 5
```

---

## Solution 16: Custom Functional Interface
```java
@FunctionalInterface
interface StringOperation {
    String apply(String s1, String s2);
}

// Concatenation
StringOperation concat = (s1, s2) -> s1 + s2;
System.out.println(concat.apply("Hello", "World")); // HelloWorld

// Compare by length (return longer string)
StringOperation longer = (s1, s2) -> s1.length() >= s2.length() ? s1 : s2;
System.out.println(longer.apply("Java", "Python")); // Python

// Using BiFunction (built-in)
BiFunction<String, String, String> biConcat = (s1, s2) -> s1 + " " + s2;
System.out.println(biConcat.apply("Hello", "World")); // Hello World
```

---

## Solution 17: Sort List of Objects Using Multiple Fields
```java
class Employee {
    String name;
    String department;
    double salary;
    
    Employee(String name, String department, double salary) {
        this.name = name;
        this.department = department;
        this.salary = salary;
    }
    // getters...
}

List<Employee> employees = Arrays.asList(
    new Employee("John", "IT", 60000),
    new Employee("Jane", "HR", 50000),
    new Employee("Bob", "IT", 70000),
    new Employee("Alice", "HR", 55000)
);

List<Employee> sorted = employees.stream()
    .sorted(Comparator.comparing(Employee::getDepartment)
            .thenComparing(Employee::getSalary, Comparator.reverseOrder()))
    .collect(Collectors.toList());

// Result: Bob(IT,70000), John(IT,60000), Alice(HR,55000), Jane(HR,50000)
```

---

## Solution 18: Filter and Transform
```java
List<Integer> numbers = Arrays.asList(-3, -2, 0, 2, 4, -5, 6);

List<Integer> result = numbers.stream()
    .filter(n -> n >= 0)
    .map(n -> n * 2)
    .collect(Collectors.toList());

System.out.println(result); // [0, 4, 8, 12]
```

---

## Solution 19: Predicate Chaining
```java
List<Integer> numbers = Arrays.asList(-10, 5, 12, 8, 20, 15, -4, 22);

Predicate<Integer> isEven = n -> n % 2 == 0;
Predicate<Integer> isPositive = n -> n > 0;
Predicate<Integer> isGreaterThan10 = n -> n > 10;

List<Integer> result = numbers.stream()
    .filter(isEven.and(isPositive).and(isGreaterThan10))
    .collect(Collectors.toList());

System.out.println(result); // [12, 20, 22]
```

---

## Solution 20: BiFunction Example
```java
BiFunction<Integer, Integer, Double> power = (base, exp) -> Math.pow(base, exp);

Double result = power.apply(2, 10);
System.out.println(result); // 1024.0

// Using IntBinaryOperator for int result
IntBinaryOperator powerInt = (base, exp) -> (int) Math.pow(base, exp);
System.out.println(powerInt.applyAsInt(2, 10)); // 1024
```

---

## Solution 21: Handle Null with Optional
```java
public String getName() {
    return null;
}

String name = Optional.ofNullable(getName())
    .orElse("Unknown");

System.out.println(name); // "Unknown"

// With default supplier (lazy evaluation)
String name2 = Optional.ofNullable(getName())
    .orElseGet(() -> "Default from supplier");
```

---

## Solution 22: Chain Optional Operations
```java
class Company {
    Department department;
    Optional<Department> getDepartment() { return Optional.ofNullable(department); }
}
class Department {
    Manager manager;
    Optional<Manager> getManager() { return Optional.ofNullable(manager); }
}
class Manager {
    String name;
    String getName() { return name; }
}

Company company = new Company();

String managerName = Optional.ofNullable(company)
    .flatMap(Company::getDepartment)
    .flatMap(Department::getManager)
    .map(Manager::getName)
    .orElse("No Manager");

System.out.println(managerName); // "No Manager"
```

---

## Solution 23: Optional with Collections
```java
List<String> names = Arrays.asList(); // empty list

String first = names.stream()
    .findFirst()
    .orElse("Default");

System.out.println(first); // "Default"

// Alternative with Optional.ofNullable for potentially null list
List<String> nullableList = null;
String result = Optional.ofNullable(nullableList)
    .flatMap(list -> list.stream().findFirst())
    .orElse("Default");
```

---

## Solution 24: Group By and Count
```java
List<String> words = Arrays.asList("cat", "dog", "elephant", "rat", "lion", "tiger");

Map<Integer, Long> groupedByLength = words.stream()
    .collect(Collectors.groupingBy(String::length, Collectors.counting()));

System.out.println(groupedByLength); // {3=3, 4=1, 5=2, 8=1}
```

---

## Solution 25: Joining Strings
```java
List<String> words = Arrays.asList("Java", "Python", "C++", "Go");

String joined = words.stream()
    .collect(Collectors.joining(", ", "[", "]"));

System.out.println(joined); // "[Java, Python, C++, Go]"
```

---

## Solution 26: Group By with Downstream Collector
```java
List<Employee> employees = Arrays.asList(
    new Employee("John", "IT", 60000),
    new Employee("Jane", "HR", 50000),
    new Employee("Bob", "IT", 70000),
    new Employee("Alice", "HR", 55000)
);

Map<String, Double> maxSalaryByDept = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.collectingAndThen(
            Collectors.maxBy(Comparator.comparingDouble(Employee::getSalary)),
            opt -> opt.map(Employee::getSalary).orElse(0.0)
        )
    ));

System.out.println(maxSalaryByDept); // {IT=70000.0, HR=55000.0}

// Simpler alternative
Map<String, Optional<Employee>> topEarners = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.maxBy(Comparator.comparingDouble(Employee::getSalary))
    ));
```

---

## Solution 27: Summarizing Statistics
```java
List<Integer> numbers = Arrays.asList(10, 20, 30, 40, 50);

IntSummaryStatistics stats = numbers.stream()
    .mapToInt(Integer::intValue)
    .summaryStatistics();

System.out.println("Count: " + stats.getCount());     // 5
System.out.println("Sum: " + stats.getSum());         // 150
System.out.println("Min: " + stats.getMin());         // 10
System.out.println("Max: " + stats.getMax());         // 50
System.out.println("Average: " + stats.getAverage()); // 30.0

// Alternative using Collectors
IntSummaryStatistics stats2 = numbers.stream()
    .collect(Collectors.summarizingInt(Integer::intValue));
```

---

## Solution 28: toMap with Merge Function
```java
List<String> words = Arrays.asList("apple", "bat", "cat", "dog", "elephant");

// Key: string, Value: length
Map<String, Integer> wordLengths = words.stream()
    .collect(Collectors.toMap(
        Function.identity(),
        String::length,
        (existing, replacement) -> existing // keep first on duplicate
    ));

System.out.println(wordLengths); // {apple=5, bat=3, cat=3, dog=3, elephant=8}

// Key: length, Value: list of words (handling duplicate keys)
Map<Integer, String> lengthToWord = words.stream()
    .collect(Collectors.toMap(
        String::length,
        Function.identity(),
        (existing, replacement) -> existing + ", " + replacement
    ));

System.out.println(lengthToWord); // {3=bat, cat, dog, 5=apple, 8=elephant}
```

---

## Solution 29: Calculate Age
```java
LocalDate birthDate = LocalDate.of(1990, 5, 15);
LocalDate today = LocalDate.now();

int age = Period.between(birthDate, today).getYears();
System.out.println("Age: " + age);

// Alternative using ChronoUnit
long ageInDays = ChronoUnit.DAYS.between(birthDate, today);
long ageInYears = ChronoUnit.YEARS.between(birthDate, today);
```

---

## Solution 30: Find Days Between Dates
```java
LocalDate startDate = LocalDate.of(2024, 1, 1);
LocalDate endDate = LocalDate.of(2024, 12, 31);

long daysBetween = ChronoUnit.DAYS.between(startDate, endDate);
System.out.println(daysBetween); // 365

// Alternative using Period
Period period = Period.between(startDate, endDate);
System.out.println(period.getMonths() + " months, " + period.getDays() + " days");
```

---

## Solution 31: Get All Fridays in a Month
```java
int year = 2024;
int month = 1;

YearMonth yearMonth = YearMonth.of(year, month);

List<LocalDate> fridays = IntStream.rangeClosed(1, yearMonth.lengthOfMonth())
    .mapToObj(day -> LocalDate.of(year, month, day))
    .filter(date -> date.getDayOfWeek() == DayOfWeek.FRIDAY)
    .collect(Collectors.toList());

System.out.println(fridays); 
// [2024-01-05, 2024-01-12, 2024-01-19, 2024-01-26]

// Alternative approach
LocalDate firstDay = LocalDate.of(year, month, 1);
LocalDate firstFriday = firstDay.with(TemporalAdjusters.firstInMonth(DayOfWeek.FRIDAY));

List<LocalDate> fridays2 = Stream.iterate(firstFriday, d -> d.plusWeeks(1))
    .takeWhile(d -> d.getMonthValue() == month) // Java 9+
    .collect(Collectors.toList());
```

---

## Solution 32: Format and Parse Dates
```java
String input = "2024-01-15 10:30:00";

// Parse
DateTimeFormatter inputFormatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
LocalDateTime dateTime = LocalDateTime.parse(input, inputFormatter);

// Format
DateTimeFormatter outputFormatter = DateTimeFormatter.ofPattern("dd-MMM-yyyy hh:mm a");
String formatted = dateTime.format(outputFormatter);

System.out.println(formatted); // "15-Jan-2024 10:30 AM"
```

---

## Solution 33: Convert to Method References
```java
List<String> list = Arrays.asList("a", "b", "c");

// a) Lambda to method reference
list.forEach(s -> System.out.println(s));
list.forEach(System.out::println); // Method reference

// b) Lambda to method reference
list.stream().map(s -> s.toUpperCase());
list.stream().map(String::toUpperCase); // Method reference

// c) Lambda to method reference
list.stream().filter(s -> s.isEmpty());
list.stream().filter(String::isEmpty); // Method reference

// d) Lambda to method reference
list.stream().sorted((s1, s2) -> s1.compareTo(s2));
list.stream().sorted(String::compareTo); // Method reference
```

---

## Solution 34: Constructor Reference
```java
class Person {
    String name;
    Person(String name) { this.name = name; }
    String getName() { return name; }
}

List<String> names = Arrays.asList("John", "Jane", "Bob");

// Using constructor reference
List<Person> people = names.stream()
    .map(Person::new)
    .collect(Collectors.toList());

people.forEach(p -> System.out.println(p.getName()));
// John, Jane, Bob

// Equivalent lambda
List<Person> people2 = names.stream()
    .map(name -> new Person(name))
    .collect(Collectors.toList());
```

---

## Solution 35: Instance Method Reference
```java
List<String> words = Arrays.asList("  hello  ", "  world  ", "  java  ");

List<String> trimmed = words.stream()
    .map(String::trim)
    .collect(Collectors.toList());

System.out.println(trimmed); // [hello, world, java]
```

---

## Solution 36: Parallel Stream Performance
```java
int n = 10_000_000;

// Sequential
long startSeq = System.currentTimeMillis();
long sumSeq = LongStream.rangeClosed(1, n).sum();
long endSeq = System.currentTimeMillis();
System.out.println("Sequential: " + (endSeq - startSeq) + "ms");

// Parallel
long startPar = System.currentTimeMillis();
long sumPar = LongStream.rangeClosed(1, n).parallel().sum();
long endPar = System.currentTimeMillis();
System.out.println("Parallel: " + (endPar - startPar) + "ms");

/*
When is parallel better?
- Large datasets (typically > 10,000 elements)
- CPU-intensive operations
- No shared mutable state
- Stateless, independent operations
- When source can be efficiently split (ArrayList > LinkedList)

When to avoid parallel:
- Small datasets (overhead > benefit)
- I/O bound operations
- Operations with side effects
- When ordering matters
- LinkedList or other poorly splittable sources
*/
```

---

## Solution 37: Custom Collector
```java
List<String> words = Arrays.asList("a", "b", "c", "d");

// Custom Collector
Collector<String, StringBuilder, String> joiningCollector = Collector.of(
    StringBuilder::new,                          // Supplier
    (sb, s) -> {                                // Accumulator
        if (sb.length() > 0) sb.append("-");
        sb.append(s);
    },
    (sb1, sb2) -> {                             // Combiner (for parallel)
        if (sb1.length() > 0 && sb2.length() > 0) {
            sb1.append("-");
        }
        sb1.append(sb2);
        return sb1;
    },
    StringBuilder::toString                      // Finisher
);

String result = words.stream().collect(joiningCollector);
System.out.println(result); // "a-b-c-d"

// Built-in equivalent
String result2 = words.stream().collect(Collectors.joining("-"));
```

---

## Solution 38: Reduce Operation
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

// Product using reduce
int product = numbers.stream()
    .reduce(1, (a, b) -> a * b);

System.out.println(product); // 120

// With Optional (no identity)
Optional<Integer> product2 = numbers.stream()
    .reduce((a, b) -> a * b);

System.out.println(product2.orElse(0)); // 120

// More complex reduce: finding max
Optional<Integer> max = numbers.stream()
    .reduce(Integer::max);
```

---

## Solution 39: FlatMap with Objects
```java
class Item {
    String name;
    double price;
    Item(String name, double price) {
        this.name = name;
        this.price = price;
    }
    String getName() { return name; }
}

class Order {
    List<Item> items;
    Order(List<Item> items) { this.items = items; }
    List<Item> getItems() { return items; }
}

List<Order> orders = Arrays.asList(
    new Order(Arrays.asList(new Item("Laptop", 999), new Item("Mouse", 25))),
    new Order(Arrays.asList(new Item("Keyboard", 75), new Item("Mouse", 25))),
    new Order(Arrays.asList(new Item("Monitor", 300)))
);

// Get all unique item names
Set<String> uniqueItems = orders.stream()
    .flatMap(order -> order.getItems().stream())
    .map(Item::getName)
    .collect(Collectors.toSet());

System.out.println(uniqueItems); // [Laptop, Mouse, Keyboard, Monitor]

// Get total value of all orders
double totalValue = orders.stream()
    .flatMap(order -> order.getItems().stream())
    .mapToDouble(item -> item.price)
    .sum();

System.out.println(totalValue); // 1424.0
```

---

## Solution 40: Infinite Streams - Fibonacci
```java
// Generate first 10 Fibonacci numbers
List<Long> fibonacci = Stream.iterate(
        new long[]{0, 1},
        arr -> new long[]{arr[1], arr[0] + arr[1]}
    )
    .limit(10)
    .map(arr -> arr[0])
    .collect(Collectors.toList());

System.out.println(fibonacci); // [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]

// Alternative: Generate infinite stream of even numbers
List<Integer> evens = Stream.iterate(0, n -> n + 2)
    .limit(10)
    .collect(Collectors.toList());
System.out.println(evens); // [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]

// Using IntStream.generate with supplier
AtomicInteger counter = new AtomicInteger(0);
List<Integer> generated = IntStream.generate(() -> counter.getAndAdd(2))
    .limit(5)
    .boxed()
    .collect(Collectors.toList());
```

---

## Quick Reference: Common Stream Operations

| Operation | Type | Description |
|-----------|------|-------------|
| `filter()` | Intermediate | Filters elements based on predicate |
| `map()` | Intermediate | Transforms elements |
| `flatMap()` | Intermediate | Flattens nested structures |
| `distinct()` | Intermediate | Removes duplicates |
| `sorted()` | Intermediate | Sorts elements |
| `limit()` | Intermediate | Limits stream size |
| `skip()` | Intermediate | Skips first n elements |
| `peek()` | Intermediate | Debug/logging without modifying |
| `collect()` | Terminal | Collects results |
| `forEach()` | Terminal | Iterates elements |
| `reduce()` | Terminal | Reduces to single value |
| `count()` | Terminal | Counts elements |
| `findFirst()` | Terminal | Returns first element |
| `findAny()` | Terminal | Returns any element |
| `anyMatch()` | Terminal | Checks if any match |
| `allMatch()` | Terminal | Checks if all match |
| `noneMatch()` | Terminal | Checks if none match |
| `min()` / `max()` | Terminal | Finds min/max |

---

## Key Interview Tips

1. **Know the difference** between `map()` and `flatMap()`
2. **Understand** intermediate vs terminal operations
3. **Remember** streams are lazy - nothing executes until terminal operation
4. **Be careful** with parallel streams - not always faster
5. **Use** `Optional` instead of null checks
6. **Know** when to use `reduce()` vs `collect()`
7. **Practice** `Collectors.groupingBy()` with downstream collectors
8. **Understand** method reference types:
   - Static: `ClassName::staticMethod`
   - Instance (bound): `instance::method`
   - Instance (unbound): `ClassName::instanceMethod`
   - Constructor: `ClassName::new`

---

Happy Coding! 🎯
