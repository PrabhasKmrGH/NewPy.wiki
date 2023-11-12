# NewPy Coding Rules

Welcome to the NewPy coding community! To ensure consistency and readability in our codebase, we follow a set of coding rules. Please adhere to these guidelines when contributing to NewPy projects.

## 1. Naming Conventions

### Functions and Classes

- Start with a capital letter.
  
  ```python
  def Function():
    # function implementation
  ```

- Follow CamelCase for multi-word names

  ```python
  class MyClass:
    # class implementation
  ```

### Variables

- Start with a lowercase letter.

  ```python
  variable = 4
  ```

- Follow camelCase for multi-word names.

  ```python
  myVariableName = "Hello, World!"
  ```
>
- Always use words rather than single-letter variables. Except for:

  - `for i in var:`

- Avoid abbreviations which might not be common.

- Use variable names that describe their purpose


## 2. Indentation

- Use 4 spaces for indentation in code and 2 spaces in doc 

- When using tabs, make sure to set tab spaces to 4 or 2 respectively

  ```python
    # Code
    def ExampleFunction():
        if condition:
            print("Indented code block")
  ```

  ```python
    # Doc
    def ExampleFunction():
      if condition:
        print("Indented code block")
  ```


## 3. String Convention

- When a string value is used as an argument or defining variable or key use single quotes `'...'`

  ```python
  SomeFuntion(x='Hello, World!')
  ```

- When a message or similar is used  then use double quotes `"..."`

  ```python
  print("Hello, World!")
  ```

- Same rules apply to multiline


## 4. Function rules:

- Always specify **Type hints** using `->`

  ```python
  def Function() -> None:
    print("Foo")
  ```

## 5. Code Readability & Comments

- Write code with variables and names to be so clear that comments are most of the time not required to be used.

- But when they do use `#` only; Even for multiline comments.

- Put 1 Space `' '` after `#`

  ```python
  # This is line 1
  # This is line 2
  ```

- Use docstrings for functions and classes. Use 3 double quotes `"""`, even for single line

```python
def Variable():

  """
  It is the function to record the program's Variable
  """
  ```


- In the intended space make sure your multiline strings are aligned with quotes. 

- Avoid complexity

> If your code doesn't work, we don't care about how fast it didn't work