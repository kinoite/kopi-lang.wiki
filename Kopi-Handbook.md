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

Hello, Kopi\!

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

Kopi supports four primary data types:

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
    let is_it_hard = false
    ```

4.  **Nil:** Represents the absence of a value. A function that doesn't explicitly `return` anything will produce a `nil` value.

## Chapter 3: Operators

Kopi supports a rich set of operators for performing math and logic.

### Arithmetic Operators

Used for mathematical calculations with numbers.

```kopi
let sum = 10 + 5         -- 15
let difference = 20 - 8    -- 12
let product = 7 * 6        -- 42
let quotient = 100 / 4     -- 25

-- Precedence is handled automatically (multiplication before addition)
let result = 5 + 10 * 2  -- result is 25, not 30
put(result)
```

### Comparison Operators

Used to compare two values, resulting in a boolean (`true` or `false`).

```kopi
10 > 5     -- true
10 < 5     -- false
10 >= 10   -- true
10 <= 5    -- false
10 == 10   -- true
10 != 5    -- true
"hello" == "hello" -- true
```

### Logical Operators

Used to combine boolean values, typically in `if` or `while` statements.

  * **`and`**: True only if both sides are true.
  * **`or`**: True if at least one side is true.
  * **`not`**: Inverts a boolean value.

<!-- end list -->

```kopi
let score = 85
let is_admin = false

if score > 80 and not is_admin {
  put("Regular user with a high score.")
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
-- Output:
-- 0
-- 1
-- 2
```

## Chapter 5: Functions

Functions are the primary way to organize and reuse code in Kopi.

### Defining and Calling Functions

Use the `fun` keyword to define a function. Call it using its name followed by parentheses.

```kopi
fun say_hello() {
  put("Hello from a function!")
}

say_hello() -- prints "Hello from a function!"
```

### Parameters and Return Values

Functions can accept arguments (parameters) and return a value using the `return` keyword.

```kopi
fun add(a, b) {
  return a + b
}

let sum = add(10, 25) -- sum is now 35
put(sum)
```

A function will implicitly return `nil` if it finishes without hitting a `return` statement.

## Chapter 6: What's Next?

The Kopi language is still growing! Here are some features planned for the future:

  * **Parentheses in Expressions:** For manual control over the order of operations, like `(5 + 10) * 2`.
  * **String Concatenation:** To join strings together with the `+` operator.
  * **Arrays:** To store lists of data.

Thank you for learning Kopi!