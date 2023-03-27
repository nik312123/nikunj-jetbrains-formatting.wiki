# Formatting
Standardized formatting is important in keeping code organized and consistent. The following formatting is what will be taken into consideration when making code.

**In addition, please apply the provided code style profile before every commit.**

## 1. Naming Conventions
Here are the conventions used and examples of them:
a. UpperCamelCase/PascalCase: `HelloWorld`
b. snake_case: `hello_world`
c. kebab-case: `hello-world`

1.1 Classes (and therefore constructors) should use UpperCamelCase/PascalCase like in a.

1.2 All variables and methods should use snake_case like in b.

1.3 All branch names should use kebab-case like in c.

1.3a Depending on the project and its complexity, you may add your username or the type of content available in the branch (e.g. nik312123/hello-world, nik312123/feature/hello-world, or nik312123/bug/hello-world)

1.4 In code, acronyms should be treated as words. For example:

BAD:
```python
ASCII_code
URL
get_element_by_ID
```

GOOD:
```python
ascii_code
url
get_element_by_id
```

1.6 Also, please be sure to name your variables appropriately (e.g. If you're using two numbers in a method, naming them `num1` and `num2` or `n1` and `n2` is vague in the majority of cases and is not friendly to look at).

1.6a Prefer longer and more descriptive variable names to abbreviated variable names where possible (e.g. `movie.genre` as opposed to `m.gen`).

## 2. Spacing
The provided code style profile takes care of the majority of spacing-related concerns when applied.

2.1 However, you must ensure that you have reasonable line breaks in code for human readability.

```python
# Good
def main() -> None:
    """
    The runner function for the program.
    :return: None
    """
    print("I will attempt to guess a number you are thinking of in a range of integers.\n")
    
    start, end = get_user_range()
    
    num_tries = math.floor(math.log2(end - start + 1)) + 1
    print("Think of a number between the start and end of the range you entered.")
    print(
        f"I will guess the number you are thinking of in {num_tries} tries or less.\n"
    )
    
    result = binary_search_guess_number(start, end)
    print()
    
    if result is None:
        print("You are a dirty cheater, aren't you? You must not even have had a number in mind.")
    else:
        print(f"I guessed your number {result[0]} in {result[1]}/{num_tries} guesses!")

# Less than ideal
def main() -> None:
    """
    The runner function for the program.
    :return: None
    """
    print("I will attempt to guess a number you are thinking of in a range of integers.\n")
    start, end = get_user_range()
    num_tries = math.floor(math.log2(end - start + 1)) + 1
    print("Think of a number between the start and end of the range you entered.")
    print(
        f"I will guess the number you are thinking of in {num_tries} tries or less.\n"
    )
    result = binary_search_guess_number(start, end)
    print()
    if result is None:
        print("You are a dirty cheater, aren't you? You must not even have had a number in mind.")
    else:
        print(f"I guessed your number {result[0]} in {result[1]}/{num_tries} guesses!")
```

## 3. Parentheses
For the most part, the provided code style profile takes care of the majority of bracket-related concerns when applied.

3.1 For multi-line statements with parentheses, align the parentheses to the corresponding indentation level for clarity

```python
# Bad
guess_comparison = prompt_until_predicate_met(f"Is your number {mid}? Enter 'h' if your number is higher, "
                                              "'l' if your number is lower, or 'c' if my guess is correct: ",
                                              lambda comparison: "Please enter 'h', 'l', or 'c'." if comparison not in {"h", "l", "c"} else None)

# Bad
guess_comparison = prompt_until_predicate_met(
    f"Is your number {mid}? Enter 'h' if your number is higher, "
    "'l' if your number is lower, or 'c' if my guess is correct: ", lambda comparison: "Please enter 'h', 'l', or 'c'." if comparison not in {"h", "l", "c"} else None
)

# Bad
guess_comparison = prompt_until_predicate_met(
    f"Is your number {mid}? Enter 'h' if your number is higher, "
    "'l' if your number is lower, or 'c' if my guess is correct: ",
    lambda comparison: "Please enter 'h', 'l', or 'c'." if comparison not in {"h", "l", "c"} else None)

# Good
guess_comparison = prompt_until_predicate_met(
    f"Is your number {mid}? Enter 'h' if your number is higher, "
    "'l' if your number is lower, or 'c' if my guess is correct: ",
    lambda comparison: "Please enter 'h', 'l', or 'c'." if comparison not in {"h", "l", "c"} else None
)

# Bad
vec = {
    "type": "FeatureCollection", "features": [{
                                                  "geometry": {"type": "Point", "coordinates": [-176.633, 51.883]},
                                                  "type": "Feature",
                                                  "properties": {"wikipedia": "Adak,_Alaska", "city": "Adak"},
                                                  "id": "Adak"
                                              }]
}

# Bad
vec = {
    "type": "FeatureCollection", "features": [{
        "geometry": {"type": "Point", "coordinates": [-176.633, 51.883]},
        "type": "Feature",
        "properties": {"wikipedia": "Adak,_Alaska", "city": "Adak"},
        "id": "Adak"
    }
    ]
}

# Good
vec = {
    "type": "FeatureCollection", "features": [{
        "geometry": {"type": "Point", "coordinates": [-176.633, 51.883]},
        "type": "Feature",
        "properties": {"wikipedia": "Adak,_Alaska", "city": "Adak"},
        "id": "Adak"
    }]
}

# Bad
vec = {
    "type": "FeatureCollection", "features": [{
        "geometry": {"type": "Point", "coordinates": [-176.633, 51.883]},
        "type": "Feature",
        "properties": {"wikipedia": "Adak,_Alaska", "city": "Adak"},
        "id": "Adak"
    }, {
        "geometry": {"type": "Point", "coordinates": [-176.633, 51.883]},
        "type": "Feature",
        "properties": {"wikipedia": "Adak,_Alaska", "city": "Adak"},
        "id": "Adak"
    }]
}

# Bad
vec = {
    "type": "FeatureCollection", "features": [
        {
            "geometry": {"type": "Point", "coordinates": [-176.633, 51.883]},
            "type": "Feature",
            "properties": {"wikipedia": "Adak,_Alaska", "city": "Adak"},
            "id": "Adak"
        }, {
            "geometry": {"type": "Point", "coordinates": [-176.633, 51.883]},
            "type": "Feature",
            "properties": {"wikipedia": "Adak,_Alaska", "city": "Adak"},
            "id": "Adak"
        }
    ]
}

# Good
vec = {
    "type": "FeatureCollection", "features": [
        {
            "geometry": {"type": "Point", "coordinates": [-176.633, 51.883]},
            "type": "Feature",
            "properties": {"wikipedia": "Adak,_Alaska", "city": "Adak"},
            "id": "Adak"
        },
        {
            "geometry": {"type": "Point", "coordinates": [-176.633, 51.883]},
            "type": "Feature",
            "properties": {"wikipedia": "Adak,_Alaska", "city": "Adak"},
            "id": "Adak"
        }
    ]
}
```

3.3 Do not break statements into multiple lines like in the 3.2 examples unless exceeding the specified maximum line length or visually cluttered

## 4. Visual Simplicity
4.1 Just as a general note, code should be made in such a way that it is readable. Although, ridiculous lengths do not need to be taken to make code readable.

4.2 The ternary operator should only be used if the subexpressions are simple, short, and easy-to-read statements

4.3 The ternary operator should not be nested

```python
# Somewhat acceptable
def example() -> int:
    if conditional:
        return x
    else:
        return y

# More acceptable (and preferred over the previous example)
def example() -> int:
    if conditional:
        return x
    return y

# Acceptable
def example() -> bool:
    return conditional1 and (conditional2 or conditional3)

# Only acceptable if x and y are both simple, easy-to-read statements (and probably preferred if so)
def example() -> int:
    return x if conditional else y

# Unacceptable (nested ternary syntax is bad, only a maximum of one should be used)
def example() -> int:
    return x if conditional1 else (y if conditional2 else z)
```

## 5. Conditional Line Continuation

5.1 If the number of conditionals exceeds three and the line containing the conditionals looks quite long, you may consider using line continuation to have the conditionals take up multiple lines.

5.2 Using one line for a conditional statement for cases where you should use multiple (line continuation) is unacceptable.

5.3 Putting conditions on multiple lines where one line should suffice is unacceptable.

```python
# Acceptable if conditionals are not too long
if conditional1 and conditional2 or conditional3:
    # Code

# Acceptable if conditionals are too long to fit on a line, though it may be better to store the results of the conditions in variables instead in this case, depending on the situation
if conditional1 \
    and conditional2 \
    and conditional3:
    # Code
```

## 6. Type hints/duck typing

6.1 Use type hints/duck typing to indicate the types of the parameters and return values of functions. Other than the standard types, the other types to educate yourself on from the `typing` module include `Callable`, `Optional`, `Tuple`, `List`, `Dict`, `Any`, `Union`, `Literal`, and `Iterator`. You can read more about these [here](https://docs.python.org/3/library/typing.html).

Examples:

```python
from typing import Callable, Optional, Tuple, List, Dict, Any

def prompt_until_predicate_met(prompt: str, error: Callable[[str], Optional[str]]) -> str:
    """
    Prompts the user for input until the error function returns None and returns the user's input.
    :param prompt: The prompt to display to the user
    :param error:  The function that takes the user's input and returns an error message if the input is invalid, or None
                   if the input is valid
    :return: The user's input
    """
    while True:
        user_input = input(prompt)
        error_message = error(user_input)
        if error_message is None:
            return user_input
        else:
            print(f"Error: {error_message}")

def binary_search_guess_number(start: int, end: int) -> Optional[Tuple[int, int]]:
    """
    Guesses the number the user is thinking of in a range of integers using binary search and returns the user's
    number and the number of guesses it took to guess the user's number if they did not cheat or None otherwise.
    :param start: The start of the range of integers
    :param end:   The end of the range of integers
    :return: The tuple of the user's number and the number of guesses it took to guess the user's number if they did
             not cheat or None otherwise
    """
    num_guesses = 0
    
    while start <= end:
        num_guesses += 1
        # Note: I am aware of //, but I use this to ensure that the result rounds towards 0 instead of -inf
        mid = int((start + end) / 2)
        
        guess_comparison = prompt_until_predicate_met(
            f"Is your number {mid}? Enter 'h' if your number is higher, "
            "'l' if your number is lower, or 'c' if my guess is correct: ",
            lambda comparison: "Please enter 'h', 'l', or 'c'." if comparison not in {"h", "l", "c"} else None
        )
        
        if guess_comparison == "h":
            start = mid + 1
        elif guess_comparison == "l":
            end = mid - 1
        else:
            return mid, num_guesses
    return None

def convert_cities_to_dict(cities: List[list]) -> List[Dict[str, Any]]:
    """
    Given a list of cities, returns a list of dictionaries where each dictionary consists of the city name, state, latitude, and longitude.
    :param cities: A list of cities, each consisting of the city name, state, latitude, and longitude
    :return: A list of dictionaries where each dictionary consists of the city name, state, country, latitude, and longitude
    """
    return [{"name": city[0], "state": city[1], "lat": city[3], "lon": city[4]} for city in cities]
```

## 7. Commenting
7.1 You must comment all of your code using `#` when you are making a one-line comment and `"""` when making a multiline comments. However, sometimes a few #s for a small multiline comment is fine. If the comment spans a good number of lines, though, use `"""`.

7.2 Single-line comments should be **on their own line** rather than to the right of a statement.

7.3 Single-line comments should have a space after the `#`.

7.4 Multiline comments should be written like the following:

```python
# Good
"""
Pretend that this is a very long comment
that has to span multiple lines
"""


# Bad
""" Pretend that this is a very long comment
that has to span multiple lines
"""

# Bad
"""
    Pretend that this is a very long comment
    that has to span multiple lines
"""
```

7.5 Do not add comments if the code is easily understandable from a glance (prevents comment spam).

7.6 Do add comments where the code may not be decipherable at first glance to a developer who has not seen the codebase before.

7.7 Use docstrings `"""` `"""` to document all classes and functions

7.8 Be sure to always use `:param`, `:return`, and `:raises` for docstring comments if applicable. (Often, `:param` and `:return` is automatically populated when you start a docstring. `:raises` may not be, however.)

* `:param` is used to explain what a parameter represents
* `:return` explains what a method returns
* `:raises` explains what exceptions a method can throw and why they are thrown

7.9 The description should always end with a period even if it is not a full sentence.

7.10 The parameters should be listed in the order the parameters are taken into the method (done automatically by PyCharm).

7.11 The order of tags (when they are applicable) should be `:param`, then `:return`, and finally `:raises`.

7.12 Also, the spacing after the `:param` tags should align their corresponding descriptions (done by the code style profile when applied).

```python
from typing import Optional


# Good (Note how the description of the method is more generic than the return)
def format_name(first_name: str, middle_initial: Optional[str], last_name: str) -> str:
    """
    Formats a name into a single string.
    :param first_name:     The first name
    :param middle_initial: The middle initial (optional)
    :param last_name:      The last name
    :return: A string in the format: "[firstName] [middleInitial]. [lastName]" (e.g. "Bob K. Jones") or "[firstName]
             [lastName]" if no middle name
    """
    if middle_initial:
        return f"{first_name} {middle_initial}. {last_name}"
    return f"{first_name} {last_name}"

# Bad (too many comments, comments to the right instead of the top, incomplete docstring)
from typing import Optional


# Good (Note how the description of the method is more generic than the return)
def format_name(first_name: str, middle_initial: Optional[str], last_name: str) -> str:
    """
    Formats a name into a single string.
    """
    
    # If the middle initial is not None, then we add it to the name
    if middle_initial:
        return f"{first_name} {middle_initial}. {last_name}"  # Format the name with the middle initial
    # Otherwise, we just return the name without the middle initial
    return f"{first_name} {last_name}"
```

## 8. Imports
8.1 Put normal imports at the top and "from" imports at the bottom. Separate these with a newline.

Example:

```python
import json
import fiona
import folium
import ipywidgets as widgets

from ipywidgets import interact
from typing import List
from geojson import Feature
```

8.2 Do not use `from` imports when the method name could conflict with other methods such as builtin methods.

8.3 Do NOT use wildcard imports. (e.g. Do not do `from module import *`.)

## 9. Lambda Expressions

9 Do not recreate lambda expressions for functions that already exist (e.g. `add` from `operators`).

```python
//Bad
def 
public static int sumIntList(final List<Integer> lst) {
    return lst.stream().reduce(0, (n1, n2) -> n1 + n2);
}

//Good
public static int sumIntList(final List<Integer> lst) {
    return lst.stream().reduce(0, Integer::sum);
}
```

11.2 Do not add type information to lambdas unless required.

```python
//Bad
public static int productIntList(final List<Integer> lst) {
    return lst.stream().reduce(0, (Integer n1, Integer n2) -> n1 * n2);
}

//Good
public static int productIntList(final List<Integer> lst) {
    return lst.stream().reduce(0, (n1, n2) -> n1 * n2);
}
```

11.3 Single-parameter lambdas should not have parentheses unless type information is required

```python
//Bad
public static List<Character> intStreamToCharStream(final List<Integer> lst) {
    return lst.stream().map((v) -> (char) v.intValue()).collect(Collectors.toList());
}

//Good
public static List<Character> intStreamToCharStream(final List<Integer> lst) {
    return lst.stream().map(v -> (char) v.intValue()).collect(Collectors.toList());
}
```

11.4 If the return for a lambda can be made in one simple statement, then do not use brackets. Conversely, if a lambda expression can be made in one very complex or long statement, then breaking it down with brackets or into separate operations is preferred.

```python
//Bad
public static int productIntList(final List<Integer> lst) {
    return lst.stream().reduce(0, (n1, n2) -> {
        final int result = n1 * n2;
        return result;
    });
}

//Bad
public static int productIntList(final List<Integer> lst) {
    return lst.stream().reduce(0, (n1, n2) -> {
        return n1 * n2;
    });
}

//Good
public static int productIntList(final List<Integer> lst) {
    return lst.stream().reduce(0, (n1, n2) -> n1 * n2);
}

//Bad
public static List<Double> weirdFunction(final List<Integer> lst) {
    return lst.stream().map(v -> Math.sqrt(Math.pow(v - 10, 3))).collect(Collectors.toList());
}

//Better but not good
public static List<Double> weirdFunction(final List<Integer> lst) {
    return lst.stream().map(v -> {
        final int minusTen = v - 10;
        final double cubed = Math.pow(v, 3);
        return Math.sqrt(cubed);
    }).collect(Collectors.toList());
}

//Good
public static List<Double> weirdFunction(final List<Integer> lst) {
    return lst.stream()
        .map(v -> v - 10)
        .map(v -> Math.pow(v, 3))
        .map(Math::sqrt)
        .collect(Collectors.toList());
}
```

## 13. Magic numbers (or constants)

13.1 If a miscellaneous constant or computed value exists and its purpose would be clearer if stored in an appropriately-named variable, store it in the appropriately-named variable.

```python
//Bad
public static <E> void heapSort(final E[] arr, final Comparator<E> comparator, final int leftIdx, final int rightIdx) {
    for(int i = (rightIdx - leftIdx) / 2 + leftIdx - 1; i >= leftIdx; --i) {
        heapifyDown(arr, comparator, leftIdx, rightIdx, i);
    }
    
    for(int i = rightIdx - 1; i > leftIdx; --i) {
        swap(arr, leftIdx, i);
        heapifyDown(arr, comparator, leftIdx, i, leftIdx);
    }
}

//Good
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
```

## 14. Other

14.8 In constructors and setters, use the field's name as the input, and use `this.[fieldName]` when setting the field.

```python
//Bad
void setAge(int a) {
    age = a;
}

//Bad
public Person(int a) {
    age = a;
}

//Good
void setAge(int age) {
    this.age = age;
}

//Good
public Person(int age) {
    this.age = age;
}
```

## Adding Profiles

[Here is the code style profile that can be used in PyCharm.](../blob/master/Nikunj.xml)

To add the code style profile to a project, do the following:

1. Download the above code style profile to any location of your choice
2. Open PyCharm
3. Open the project to which you wish to add the profile
4. In the menu bar, do the following:
* On Windows and Ubuntu, go to File → Settings
* On macOS, go to PyCharm → Preferences
5. Go to Editor → Code Style
6. In the "Scheme" field dropdown, change the scheme to "Project"
7. Click the cog to the right of the "Scheme" field, click "Import Scheme"
8. Navigate to the profile you downloaded in step 1, and select it for importing
9. Once it has been imported, click "OK"

[Here is the Inspections profile that can be used in PyCharm](../blob/master/Nikunj%20Inspections.xml)

To add the inspections profile to a project, do the following:

1. Download the above inspections profile to any location of your choice
2. Open PyCharm
3. Open the project to which you wish to add the profile
4. In the menu bar, do the following:
* On Windows and Ubuntu, go to File → Settings
* On macOS, go to PyCharm → Preferences
5. Go to Editor → Inspections
6. In the "Profile" field dropdown, change the profile to "Project Default"
7. Click the cog to the right of the "Scheme" field, and click "Import Profile"
8. Navigate to the profile you downloaded in step 1, and select it for importing
9. Once it has been imported, click "OK"

Note that the above profiles are **NOT** a substitute for the formatting specified above.

If you may have an exception to the above rules or a confusing edge case, please contact Nikunj.
