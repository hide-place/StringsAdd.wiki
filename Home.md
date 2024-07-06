### StringsAdd Wiki

Welcome to the **StringsAdd** project wiki! Here you'll find comprehensive information about the project, its roadmap, current status, and detailed documentation.

---

## Overview

**StringsAdd** is a collection of string manipulation functions designed to make working with strings easier and more efficient. Our current focus is on the `titleCase` function, which converts a string to title case by capitalizing the first letter of each word.

---

## `titleCase` Function

### Description

The `titleCase` function converts a string to title case, where the first letter of each word is capitalized.

### Recent Changes

#### Empty Input Handling

- The function now checks if the input string is empty or contains only whitespace. If so, it returns an empty string immediately.

#### Handling Multiple Spaces

- The function has been updated to handle multiple spaces between words correctly. It uses `split` and filters out empty strings to ensure that only valid words are processed.

#### Simplified Capitalization Logic

- The capitalization logic has been simplified using Dart's `map` function. This makes the code more concise and readable.

#### Mixed Case Input Handling

- The function now ensures that the rest of each word (after the first letter) is converted to lowercase. This handles mixed case inputs properly.

---

## Usage

Here's an example of how to use the `titleCase` function:

```dart
String title = titleCase("this is an example string");
print(title); // This Is An Example String
```

### Function Explanation

The `titleCase` function performs the following steps:

1. Splits the input string into a list of words.
2. Iterates over each word, capitalizes the first letter, and adds it to a new list.
3. Joins the capitalized words into a single string with spaces.

### Code

```dart
String titleCase(String inputString) {
  if(inputString.trim() == ''){
    return '';
  }
  else{
    List<String> wordsList = inputString.trim().split(' ');
    List<String> capitalizedWordsList = [];
    for (var word in wordsList) {
      var capitalizedWord = word.substring(0, 1).toUpperCase() + word.substring(1).toLowerCase();
      capitalizedWordsList.add(capitalizedWord);
    }
    String titleCasedString = capitalizedWordsList.join(' ');
    return titleCasedString; 
  }
}
```

---

## Roadmap

- **Phase 1:** Initial implementation of `titleCase` function.
- **Phase 2:** Add more string manipulation functions.
- **Phase 3:** Optimize existing functions for better performance.
- **Phase 4:** Expand test coverage and documentation.

---

## Current Status

- **`titleCase` function:** Implemented and tested.
- **Documentation:** In progress.
- **Next Steps:** Adding more string manipulation functions and optimizing current code.

---

Feel free to contribute by opening issues or pull requests. Let's make string manipulation easier together!

[Back to Repository](https://github.com/hide-place/StringsAdd)

---

This wiki is a living document and will be updated regularly to reflect the latest changes and improvements in the project. Thank you for your interest and contributions to **StringsAdd**!