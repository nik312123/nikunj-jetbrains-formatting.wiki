# Formatting
Standardized formatting is important in keeping code organized and consistent. The following formatting is what will be taken into consideration when making code.

**In addition, please apply the provided code style profile before every commit.**

## 1. Naming Conventions
Here are the conventions used and examples of them:

1. UpperCamelCase/PascalCase: `HelloWorld`
2. camelCase: `helloWorld`
3. UPPER_SNAKE_CASE: `HELLO_WORLD`
4. kebab-case: `hello-world`

1.1 Classes (and therefore constructors) should use UpperCamelCase/PascalCase like in (1).

1.2 All class fields, method variables, and methods themselves should use camelCase like in (2).

1.3 `static final` variables should use UPPER_SNAKE_CASE like in (3) (overrides 1.2).

1.4 All branch names should use kebab-case like in (4).

1.4a Depending on the project and its complexity, you may add your username or the type of content available in the branch (e.g. nik312123/hello-world, nik312123/feature/hello-world, or nik312123/bug/hello-world).

(1.1 – 1.3 is checked by the CheckStyle profile below.)

1.5 In code, acronyms should be treated as words. For example:

BAD:
```java
ASCIICode
String URL
getElementByID
```

GOOD:
```java
asciiCode
String url
getElementById
```

1.6 Please be sure to name your variables appropriately (e.g. If you're using two numbers in a method, naming them `num1` and `num2` or `n1` and `n2` is vague in the majority of cases and is not friendly to look at).

1.7 Prefer unabbreviated variable names when possible (e.g. prefer `cookieString` to `cookieStr`, `context` to `ctx`, etc.)

1.8 Do not put types in your variable names. For example, if you have a list of users, don't put `usersList`; put `users`. Also, don't use Hungarian notation (e.g. `iSpeed`, `bValid`, etc.). 

1.9 When possible, put units in your variable names. For example, `delaySeconds` is better than just `delay`.

1.9a Alternatively, if possible, using types that remove ambiguity are even better. For example, `Duration delay` instead of `int delaySeconds`.

1.10 Classes should not be named with `Base`, `Abstract`, or similar keywords. If you ever find yourself unable to come up with a good name for the superclass, it probably means that you should rename the subclass instead.

1.11 Do not bundle a giant collection of widely-used functions in a project into a general utility class or module. See if such functions can be moved into an already existing class with some modifications, made into some collection class, or specific utility classes with descriptive names (e.g. `Pager`, `Cookie`, etc.

## 2. Spacing
The provided code style profile takes care of the majority of spacing-related concerns when applied.

2.1 However, you must ensure that you have reasonable line breaks in code for human readability.

```java
// Good
public void draw(final Graphics g) {
    final Graphics2D g2d = (Graphics2D) g.create();
    g2d.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
    
    // Fills the background portion of the health bar
    g2d.setColor(back);
    g2d.fill(this);
    
    // Fills the foreground of the health bar, depending on how much health is remaining
    g2d.setColor(front);
    if(horizontal)
        filledRect.width = width * healthNumber;
    else
        filledRect.height = height * healthNumber;
    g2d.fill(filledRect);
}

// Less than ideal
public void draw(final Graphics g) {
    final Graphics2D g2d = (Graphics2D) g.create();
    g2d.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
    // Fills the background portion of the health bar
    g2d.setColor(back);
    g2d.fill(this);
    // Fills the foreground of the health bar, depending on how much health is remaining
    g2d.setColor(front);
    if(horizontal)
        filledRect.width = width * healthNumber;
    else
        filledRect.height = height * healthNumber;
    g2d.fill(filledRect);
}
```

## 3. Brackets and parentheses
For the most part, the provided code style profile takes care of the majority of bracket-related concerns when applied.

3.1 For simple one-line statements, however, the brackets should still be included, and the brackets should be on lines independent from the code. This mainly applies to conditionals (`if`, `else if`, `else`) and loops (`while`, `for`).

```java
// Good
if(x) {
    statement;
}

// Bad
if(x)
    statement;
if(x) statement;
if(x) { statement; }
if(x) {statement;}
```

3.2 For multi-line statements with parentheses, align the parentheses to the corresponding indentation level for clarity.

```java
// Bad
Assertions.fail(
    "Unable to create test_opl_more_seats_than_candidates_audit_actual.txt or test_opl_more_seats_than_candidates_report_actual.txt");

// Bad
Assertions.fail(
                "Unable to create test_opl_more_seats_than_candidates_audit_actual.txt or test_opl_more_seats_than_candidates_report_actual.txt");

// Good
Assertions.fail(
    "Unable to create test_opl_more_seats_than_candidates_audit_actual.txt or test_opl_more_seats_than_candidates_report_actual.txt"
);

// Bad
final InstantRunoffSystem instantRunoffSystem = (InstantRunoffSystem) Assertions.assertDoesNotThrow(() ->
    VotingStreamParser.parse(new InputStream[] {inputStream1, inputStream2, inputStream3}, new String[] {inputPath1, inputPath2,
        inputPath3}, NULL_OUTPUT, NULL_OUTPUT, HEADER_SYSTEM_MAP));

// Good
final InstantRunoffSystem instantRunoffSystem = (InstantRunoffSystem) Assertions.assertDoesNotThrow(() ->
    VotingStreamParser.parse(
        new InputStream[] {inputStream1, inputStream2, inputStream3},
        new String[] {inputPath1, inputPath2, inputPath3},
        NULL_OUTPUT,
        NULL_OUTPUT,
        HEADER_SYSTEM_MAP
    )
);

// Bad
Assertions.assertDoesNotThrow(() -> CompareInputStreams.compareFiles(
    new FileInputStream(expectedAudit),
    new FileInputStream(auditOutputPath))
);

// Good
Assertions.assertDoesNotThrow(() -> CompareInputStreams.compareFiles(
    new FileInputStream(expectedAudit),
    new FileInputStream(auditOutputPath)
));
```

3.3 Do not break statements into multiple lines like in the 3.2 examples unless exceeding the specified maximum line length.

## 4. Visual Simplicity
4.1 Just as a general note, code should be made in such a way that it is readable. Although, ridiculous lengths do not need to be taken to make code readable.

4.2 The ternary operator should only be used if the subexpressions are simple, short, and easy-to-read statements.

4.3 The ternary operator should not be nested.

```java
// Somewhat acceptable
public static type example() {
    if(conditional) {
        return x;
    }
    else {
        return y;
    }
}

// Somewhat more acceptable
public static type example() {
    if(conditional) {
        return x;
    }
    return y;
}

// Acceptable
public static type example() {
    return conditional1 && (conditional2 || conditional3);
}

// Only acceptable if x and y are both simple, easy-to-read statements
public static type example() {
    return conditional ? x : y;
}

/*
 * Acceptable if x and y need to be on separate lines as longer statements but should
 * be if/else if the statements are still too long or require multiple lines
 */
public static type example() {
    return conditional
        ? x
        : y;
}

// Unacceptable (nested ?: syntax is bad, only a maximum of one should be used)
public static type example() {
    return conditional1 ? x : (conditional2 ? y : z);
}
```

4.4 Reduce nesting where applicable. See [this video](https://www.youtube.com/watch?v=CFRhGnuXG-4) for reference.

```java
// Bad
public static void addUser(final String userString) {
    final String[] userIdAndName = userString.split(":");
    
    if(userIdAndName.length == 2) {
        final int userId = Integer.parseInt(userIdAndName[0]);
        
        if(userId >= 0) {
            String userName = userIdAndName[1];
            
            if(users.contains(userId)) {
                users.get(userId).setName(userName);
            }
            else {
                users.put(userId, new User(userName));
            }
        }
        else {
            throw new IllegalArgumentException(String.format("User ID '%d' must be nonnegative", userId));
        }
    }
    else {
        throw new IllegalArgumentException(String.format("User string '%s' must only contain one colon (':')", userString));
    }
}

// Good
public static void addUser(final String userString) {
    final String[] userIdAndName = userString.split(":");
    
    if(userIdAndName.length != 2) {
        throw new IllegalArgumentException(String.format("User string '%s' must only contain one colon (':')", userString));
    }
    
    final int userId = Integer.parseInt(userIdAndName[0]);
    
    if(userId < 0) {
        throw new IllegalArgumentException(String.format("User ID '%d' must be nonnegative", userId));
    }
    
    String userName = userIdAndName[1];
    
    if(users.contains(userId)) {
        users.get(userId).setName(userName);
    }
    else {
        users.put(userId, new User(userName));
    }
}
```

## 5. Conditional Line Continuation

5.1 If the number of conditionals exceeds three and the line containing the conditionals looks quite long, you may consider using line continuation to have the conditionals take up multiple lines.

5.2 Using one line for a conditional statement for cases where you should use multiple (line continuation) is unacceptable.

5.3 Putting conditions on multiple lines where one line should suffice is unacceptable.

```java
// Acceptable if conditionals are not too long
if(conditional1 && conditional2 || conditional3) {
    // Code
}

// Acceptable if conditionals are too long to fit on a line
if(conditional1
   && conditional2
   || conditional3) {
    // Code
}
```

## 6. Commenting
6.1 You must comment all of your code using `//` when you are making a one-line comment and `/*` `*/` when making a multiline comment.

6.2 Single-line comments should be **on their own line** rather than to the right of a statement.

6.3 Single-line comments should have a space after the double slash.

6.4 Multiline comments should be written like the following:

```java
// Good
/*
 * Pretend that this is a very long comment
 * that has to span multiple lines
 */

// Bad
/*
   Pretend that this is a very long comment
   that has to span multiple lines
 */
```

6.5 Do not add comments if the code is easily understandable from a glance (prevents comment spam).

6.6 Do add comments where the code may not be decipherable to a reasonably-experienced developer or does something that seems peculiar without context.

6.7 Prefer capitalizing the starting letter of phrases in comments where applicable (e.g. `// Regex to match an integer` instead of `// regex to match an integer`)

6.8 Use JavaDoc comments `/**` `*/` to documenting all class fields, all methods, all classes, and all constructors.

6.9 Be sure to always use `@param`, `@return`, and `@throws` for JavaDoc comments if applicable. (Often, `@param` and `@return` is automatically populated when you start a JavaDoc comment. `@throws` may not be, however.)

* `@param` is used to explain what a parameter represents.
* `@return` explains what a method returns.
* `@throws` explains what exceptions a method can throw and why they are thrown.

6.10 The parameters should be listed in the order the parameters are taken into the method (done automatically by IntelliJ).

6.11 The order of tags (when they are applicable) should be `@param`, then `@return`, and finally `@throws`.

6.12 Also, the spacing after the `@param` tags should align their corresponding descriptions (done by the code style profile when applied).

```java
// Good (Note how the description of the method is generic)
/**
 * Returns the full name of a person.
 *
 * @param firstName     The first name of a person
 * @param middleInitial The middle initial of a person
 * @param lastName      The last name of a person
 * @return A string in the format: "[firstName] [middleInitial]. [lastName]" (e.g. "Bob K. Jones") or "[firstName] [lastName]" if no middle name
 * @throws NullPointerException Thrown if firstName or lastName is null
 */
public static String name(final String firstName, final Character middleInitial, final String lastName) {
    Objects.requireNonNull(firstName);
    Objects.requireNonNull(lastName);
    
    if(middleInitial == null) {
        return firstName + " " + lastName;
    }
    return String.format("%s %c. %s", firstName, middleInitial, lastName);
}

// Bad
/**
 * Returns the full name of a person
 */
public static String name(final String firstName, final Character middleInitial, final String lastName) {
    Objects.requireNonNull(firstName); // Comment
    Objects.requireNonNull(lastName);
    
    // Let's put another here!
    if(middleInitial == null) {
        return firstName + " " + lastName;
    }
    return String.format("%s %c. %s", firstName, middleInitial, lastName); // Commenting is fun
} // Comments everywhere!
```

## 7. Chaining Objects
7.1 Simply put, do not have more than two levels of object creation nested.

```java
// Bad
Object1 myObj = new Object1(new Object2(new Object3(1, 5)));

// Good
Object3 myObj3 = new Object3(1, 5);
Object2 myObj2 = new Object2(myObj3);
Object myObj = new Object(myObj2);

// Good as long as it is reasonably readable
Object3 myObj3 = new Object3(1, 5);
Object myObj = new Object(new Object2(myObj3));
```

## 8. Imports
8.1 The import order isn't important. Let your IDE handle it when formatting.

8.2 Do not use static imports.

8.3 Do NOT use wildcard imports (e.g. `java.util.*`).

## 9. Sleeping
9.1 Use `TimeUnit` sleep methods over `Thread.sleep()` due to readability.

9.2 On that note, do not use sleeping in programs where timing is key. Sleeping is only when an approximate delay is necessary.

9.3 Additionally, do not use sleeping in cases where it will delay the whole code. Use threads or timers instead.

## 10. Final

10.1 Classes that only have private constructors should be declared `final`.

10.2 Parameters that never have their value changed should be declared `final`.

10.3 Local variables that never have their value changed should be declared `final`, including in for-each loops.

The above is checked by the CheckStyle profile below when run, though it tries to always make parameters final. If a parameter is modified in the method, then you may ignore the CheckStyle error that comes up.

## 11. Lambda Expressions

11.1 Do not recreate lambda expressions for functions that already exist (e.g. `Integer::compareTo`). IntelliJ will often tell you if this is the case.

```java
// Bad
public static int sumIntList(final List<Integer> lst) {
    return lst.stream().reduce(0, (n1, n2) -> n1 + n2);
}

// Good
public static int sumIntList(final List<Integer> lst) {
    return lst.stream().reduce(0, Integer::sum);
}
```

11.2 Do not add type information to lambdas unless required.

```java
// Bad
public static int productIntList(final List<Integer> lst) {
    return lst.stream().reduce(0, (Integer n1, Integer n2) -> n1 * n2);
}

// Good
public static int productIntList(final List<Integer> lst) {
    return lst.stream().reduce(0, (n1, n2) -> n1 * n2);
}
```

11.3 Single-parameter lambdas should not have parentheses unless type information is required.

```java
// Bad
public static List<Character> intStreamToCharStream(final List<Integer> lst) {
    return lst.stream().map((v) -> (char) v.intValue()).collect(Collectors.toList());
}

// Good
public static List<Character> intStreamToCharStream(final List<Integer> lst) {
    return lst.stream().map(v -> (char) v.intValue()).collect(Collectors.toList());
}
```

11.4 If the return for a lambda can be made in one simple statement, then do not use brackets. Conversely, if a lambda expression can be made in one very complex or long statement, then breaking it down with brackets or into separate operations is preferred.

```java
// Bad
public static int productIntList(final List<Integer> lst) {
    return lst.stream().reduce(0, (n1, n2) -> {
        final int result = n1 * n2;
        return result;
    });
}

// Bad
public static int productIntList(final List<Integer> lst) {
    return lst.stream().reduce(0, (n1, n2) -> {
        return n1 * n2;
    });
}

// Good
public static int productIntList(final List<Integer> lst) {
    return lst.stream().reduce(0, (n1, n2) -> n1 * n2);
}

// Bad
public static List<Double> weirdFunction(final List<Integer> lst) {
    return lst.stream().map(v -> Math.sqrt(Math.pow(v - 10, 3))).collect(Collectors.toList());
}

// Good (may alternatively be better to extract above function and use it in the mapping instead if it is more cohesive)
public static List<Double> weirdFunction(final List<Integer> lst) {
    return lst.stream()
        .map(v -> v - 10)
        .map(v -> Math.pow(v, 3))
        .map(Math::sqrt)
        .collect(Collectors.toList());
}
```

## 12. Testing with JUnit

12.1 Each testing class should end with `Test`.

12.2 If a testing class is for a specific class `ClassName`, then the testing class should be named `ClassNameTest`.

12.3 If testing some method `methodName` in a testing class, then the testing method should start with `testMethodName` and be followed with text representing the method's purpose.

For example, let us say we had the following method for which we wish to create a test:

```java
public static <E> void swap(final E[] arr, final int idx1, final int idx2) {
    final E tmp = arr[idx1];
    arr[idx1] = arr[idx2];
    arr[idx2] = tmp;
}
```

Let us say that we wish to confirm that swapping an element with itself results in the same list. Here might be what the test method looks like:

```java
// Tests that the swap function works correctly when using the same index twice
@Test
void testSwapSameIndex() {
    final Integer[] arr = new Integer[] {1, 2, 3, 4, 5};
    swap(arr, 3, 3);
    Assertions.assertEquals(new Integer[] {1, 2, 3, 4, 5}, arr);
}

```

12.4 A testing class should be package-private and final (e.g. `final class ClassNameTest`).

12.5 A testing class should have a private constructor with no arguments and no constructor body to prevent instantiation (e.g. `private ClassName() {}`).

12.6 Tests should not involve random elements. Rather, tests should be specifically chosen to account for general and edge cases with a decent breadth across possible situations.

12.7 Each test method should have a comment explaining what the test method is testing (see above for an example).

12.8 Each item being tested should be in an independent method. For example, you should not put all of the tests for a method in a single test method.

## 13. Magic numbers (or constants)

13.1 If a miscellaneous constant or computed value exists and its purpose would be clearer if stored in an appropriately-named variable, store it in the appropriately-named variable.

```java
// Bad
public static <E> void heapSort(final E[] arr, final Comparator<E> comparator, final int leftIdx, final int rightIdx) {
    for(int i = (rightIdx - leftIdx) / 2 + leftIdx - 1; i >= leftIdx; --i) {
        heapifyDown(arr, comparator, leftIdx, rightIdx, i);
    }
    
    for(int i = rightIdx - 1; i > leftIdx; --i) {
        swap(arr, leftIdx, i);
        heapifyDown(arr, comparator, leftIdx, i, leftIdx);
    }
}

// Good
public static <E> void heapSort(final E[] arr, final Comparator<E> comparator, final int leftIdx, final int rightIdx) {
    final int midIndex = (rightIdx - leftIdx) / 2 + leftIdx;
    
    for(int i = midIndex - 1; i >= leftIdx; --i) {
        heapifyDown(arr, comparator, leftIdx, rightIdx, i);
    }
    
    for(int i = rightIdx - 1; i > leftIdx; --i) {
        swap(arr, leftIdx, i);
        heapifyDown(arr, comparator, leftIdx, i, leftIdx);
    }
}

// Bad
public static double metersToFeet(final double meters) {
    return meters * 5280 / 1609;
}

// Good
private static int FEET_PER_MILE = 5280;
private static int METERS_PER_MILE = 1609;

public static double metersToFeet(final double meters) {
    return meters * FEET_PER_MILE / METERS_PER_MILE;
}
```

## 13. Miscellaneous

13.1 If measuring time in any way, use `System.nanoTime()` over `System.currentTimeMillis()` because `System.currentTimeMillis()` is dependent on the system clock, which can be modified by the user, and is often less precise.

13.2 If you override the `equals()` method in your class, always check for whether an argument is `null`.

13.3 If you override the `equals()` method in your class, always check for whether the argument is equal to the current instance.

13.4 If you override the `equals()` method in your class, always check for whether an argument is an instance of the current class (or a superclass).

13.5 If you override the `equals()` method in your class, always check that the fields being used in the equality check are nonnull or that nullity is accounted for in the checks.

13.6 If `equals()` is overridden for a class, then `hashcode()` must also be overwritten. (IntelliJ has some very nice ways of automatically generating `equals()` and `hashcode()`, though some of the above formatting rules will need to be applied to the generated methods to maintain formatting integrity.)

13.7 If a class implements `Comparable`, `compareTo()` method must return `0` if and only if `equals()` returns `true` for the same argument.

## 14. Other

14.1 Do not nest classes unless they are short, readable, and are only used when the parent class is used. A potential exception may be anonymous classes.

14.2 If a method overrides a super method, annotate it with `@Override` (e.g. `toString`).

14.3 We will use pre-increment and pre-decrement. (i.e. `++i` and `--i` instead of `i--` and `i++`).

14.4 Whenever possible, ensure type safety.

14.5 If you use `Scanner` or another construct related to I/O, close it where applicable (e.g. `Scanner.close()`).

14.6 The keyword `this` should be used where possible to drive clarity when referencing instance fields and instance methods.

14.7 In the constructor of a class, do not pass `this` to any methods.

## Adding Profiles

[Here is the code style profile that can be used in IntelliJ.](../blob/master/Nikunj.xml)

To add the code style profile to a project, do the following:

1. Download the above code style profile to any location of your choice.
2. Open IntelliJ IDEA.
3. Open the project to which you wish to add the profile.
4. In the menu bar, do the following:
* On Windows and Ubuntu, go to File → Settings.
* On macOS, go to IntelliJ IDEA → Preferences.
5. Go to Editor → Code Style → Java.
6. In the "Scheme" field dropdown, change the scheme to "Project".
7. Click the cog to the right of the "Scheme" field, click "Import Scheme," and click "IntelliJ IDEA code style XML".
8. Navigate to the profile you downloaded in step 1, and select it for importing.
9. Once it has been imported, click "OK".

[Here is the CheckStyle profile that can be used in IntelliJ.](../blob/master/Nikunj%20Checks.xml)

To add the CheckStyle profile to a project, do the following:

1. Download the above CheckStyle profile to any location of your choice.
2. Open IntelliJ IDEA.
3. In the menu bar, do the following:
    * On Windows and Ubuntu, go to File → Settings.
    * On macOS, go to IntelliJ IDEA → Preferences.
4. Go to Plugins.
5. Select the "Marketplace" tab.
6. Search CheckStyle-IDEA.
7. If applicable, click "Search in Marketplace".
8. Click the "Install" button on the plugin that comes up by Jamie Shiell with over 3.7M downloads.
9. Click OK, and restart your IDE.
10. Repeat step 2.
11. Open the project to which you wish to add the profile.
12. Go to Tools → Checkstyle.
13. Click the checkbox "Treat Checkstyle errors as warnings".
14. Click the + button directly underneath "Configuration File".
15. Put "Nikunj Checks" without quotes into the Description box.
16. Click the "Browse" button, navigate to the file downloaded in step 1, and select it for importing.
17. Click the "Next" button.
18. Click the "OK" button in the pop-up window once it says that no errors have been found.
19. Click the "OK" button in the preferences/settings window.

[Here is the Inspections profile that can be used in IntelliJ.](../blob/master/Nikunj%20Inspections.xml)

To add the inspections profile to a project, do the following:

1. Download the above inspections profile to any location of your choice.
2. Open IntelliJ IDEA.
3. Open the project to which you wish to add the profile.
4. In the menu bar, do the following:
    * On Windows and Ubuntu, go to File → Settings.
    * On macOS, go to IntelliJ IDEA → Preferences.
5. Go to Editor → Inspections.
6. In the "Profile" field dropdown, change the profile to "Project Default".
7. Click the cog to the right of the "Scheme" field, and click "Import Profile".
8. Navigate to the profile you downloaded in step 1, and select it for importing.
9. Once it has been imported, click "OK".

Note that the above profiles are **NOT** a substitute for the formatting specified above.

If you may have an exception to the above rules or a confusing edge case, please contact Nikunj.
