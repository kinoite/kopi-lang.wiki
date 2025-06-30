# The Kopi Handbook

Welcome to the official handbook for the Kopi programming language!

Kopi is a fast, modern, and lightweight scripting language built in Rust. It's designed to be simple, readable, and powerful. This guide will walk you through everything you need to know to become a productive Kopi programmer.

## Chapter 1: Getting Started

### Your First Program

The best way to start is with the **Koshi** package manager, the official tool for managing Kopi projects.

1.  Open your terminal and create a new project:
    ```bash
    koshi new hello_kopi
    ```

2.  Navigate into your new project directory:
    ```bash
    cd hello_kopi
    ```

3.  Inside, you'll find a `src/main.kp` file. Run it with:
    ```bash
    koshi run
    ```

You should see the following output:
````

Hello, Kopi!

````

The code that produced this is in `src/main.kp`:
```kopi
put("Hello, Kopi!")
````

The `put()` function is Kopi's built-in way to print text to the console.

### Comments

Kopi supports two styles of comments, inspired by Lua. The interpreter will completely ignore these.

```kopi
-- This is a single-line comment.

--[[
  This is a multi-line block comment.
  It's useful for writing longer descriptions
  without needing '--' on every line.
]]--
```

## Chapter 2: Variables and Data Types

### Declaring Variables

You can declare a variable using the `let` keyword. You can change its value later by assigning a new value with `=`.

```kopi
-- Declaration
let message = "This is a message."
put(message)

-- Reassignment
message = "This is a new message."
put(message)
```

### Data Types

Kopi supports five primary data types:

1.  **Numbers:** All numbers in Kopi are 64-bit floating-point numbers.

    ```kopi
    let my_integer = 100
    let my_float = 3.14
    ```

2.  **Strings:** A sequence of characters wrapped in double quotes.

    ```kopi
    let greeting = "Hello, Kopi programmer!"
    ```

3.  **Booleans:** Can only be `true` or `false`. They are essential for control flow.

    ```kopi
    let is_kopi_fun = true
    ```

4.  **Arrays:** An ordered collection of other values. You can create an array with square brackets `[]` and access elements by their index, starting from `0`.

    ```kopi
    let my_list = [10, "hello", true]
    put(my_list[0]) -- prints 10
    put(my_list[1]) -- prints "hello"
    ```

5.  **Nil:** Represents the absence of a value. A function that doesn't explicitly `return` anything will produce a `nil` value.

## Chapter 3: Operators

### Arithmetic Operators

The `+` operator can be used for both adding numbers and concatenating strings.

```kopi
-- For numbers
let result = (5 + 10) * 2  -- result is 30
put(result)

-- For strings
let message = "Hello, " + "world!"
put(message)
```

### Comparison and Logical Operators

Kopi supports a full range of operators to create complex logical conditions.

```kopi
let score = 95
let is_admin = false

if (score >= 90 and not is_admin) or score > 99 {
    put("You have access!")
}
```

## Chapter 4: Control Flow

### `if`/`else` Statements

Execute code conditionally. The `else` block is optional.

```kopi
let temperature = 32

if temperature > 30 {
  put("It's a hot day!")
} else {
  put("It's not too hot.")
}
```

### `while` Loops

Execute a block of code repeatedly as long as a condition is true.

```kopi
let counter = 0
while counter < 3 {
  put(counter)
  counter = counter + 1
}
```

## Chapter 5: Functions

Functions are the primary way to organize and reuse code in Kopi. They can accept parameters and return values.

```kopi
fun add(a, b) {
  return a + b
}

let sum = add(10, 25) -- sum is now 35
put(sum)
```

## Chapter 6: The Standard Library

Kopi includes a standard library with useful functions, organized into modules. You must `import` a module to use its functions.

### Built-in Functions

Some functions are so common that they are always available without needing to be imported.

  * `put(value)`: Prints the string representation of any value to the console.
  * `len(value)`: Returns the length of a string or an array.

```kopi
put(len("hello"))      -- prints 5
put(len([1, 2, 3])) -- prints 3
```

### `io` Module

Provides functions for input and output.

  * `io.write(path, content)`: Writes the given string content to a file at the specified path.

```kopi
import io
io.write("myfile.txt", "Hello from Kopi!")
```

### `os` Module

Provides functions for interacting with the operating system.

  * `os.sleep(seconds)`: Pauses the execution of the script for the given number of seconds.

```kopi
import os
put("Waiting...")
os.sleep(2)
put("Done!")
```

### `color` Module

Provides functions for colorizing text in the terminal.

  * `color.apply(text, hex_string)`: Applies an RGB color to a string.


```kopi
import color

let red_text = color.apply("This is red!", "FF0000")
put(red_text)
```

## Chapter 7: What's Next?

The Kopi language is still growing! Here are some features planned for the future:

  * **`for` Loops:** For easier iteration over arrays.
  * **Maps:** A data structure for key-value pairs.
  * An expanded standard library with more modules and functions.

Thank you for learning Kopi!