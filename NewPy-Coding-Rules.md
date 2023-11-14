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

- For multiline always use 3 single quote `’’’...’’’`. Double quote `”””` is reserved for [doc strings](#6-doc-strings) only. 


## 4. Function rules:

- **Type setting** using `->` for Functions are compulsory.

  ```python
  def Function() -> None:
    print("Foo")
  ```

- **Type setting** using `:` for Functions' arguments are compulsory.

  ```python
  def Function(mess:str) -> None:
    print(mess)
  ```

> Tip for new programmers: When you use default value you don't need to specify Type setting as by the value it is understood. However if the default value type would be different than when needed, then specify in the [doc strings](#6-doc-strings). And Welcome To Python 😄 

- Helper functions contains `_` based on following rules:

  - Those functions that are inside class or object are meant only to be used within the class only, regardless whether it's allowed or not: Use 2 `__` at the START ONLY.

    ```python 
    def __Helper(): pass
    ```

  - Those functions that are not inside any class or object live in the global scope of that file contains. And aren't very specific function to the file purpose and can be useful by other file: Should use 1 `_` at the START ONLY.

    ```python 
    def _Helper(): pass
    ```

## 5. Code Readability & Comments

- Write code with variables and names to be so clear that comments are most of the time not required to be used.

- But when they do use `#` only; Even for multiline comments.

- Put 1 Space `' '` after `#`

  ```python
  # This is line 1
  # This is line 2
  ```

- Use docstrings for functions and classes. Refer [doc strings](#6-doc-strings) Guidelines below.

```python
def Variable():

  """
  It is the function to record the program's Variable
  """
  ```


- In the intended space make sure your multiline strings are aligned with quotes. 

- Avoid complexity

> If your code doesn't work, we don't care about how fast it didn't work

## 6. Doc strings

### Functions & methods

- Use 3 double quotes only `"""`

- Use below format:

```python
"""
<Description> and if multi line use '- ' for list. Also description is not restraint at the start. Can be anywhere. Refer to Example 2.
        
Args: <--- Can be ignored when no args are taken
  <name> (<type>): <Use>

Raises: <-- can be ignored when no raise statements are there.
  <Error raises>: <When or why>

 Returns:
  <type>: <description, if not None>
""" 
```

Example 1: 

```python
def ScopeAdder(self, name:str) -> bool:

  """
  Adds new element to self.scope representing new code block scope
        
  Args:
    name (str): It is the name of Scope by User that is requested to be added.

  Raises:
    errorManager.MoreScopesThanIndex: Refer to errorManager
    errorManager.MoreScopesIndex: Refer to errorManager

   Returns:
    bool: Its output describes wether the function was able to add it sucessfuly or not.
  """
```

Example 2:

```python
def __GarbageHandler(self, mode:str, extraArgs=None) -> None:
  """
  - This is Executing function for all actions related to deletion and maintainance of variables.


  Args:
    mode (str): described below
    extraArgs (List, optional): It is used as extra arguments when needed; every mode will list them below if they need it. Defaults to None.    
            
  - It consits of multiple modes, each performing required task.
            
  - unsucessful addition of Scope: This reduces the ScopeCounter or drops the latest scope
            
  - Uknown error in addition of Scope: 
    - This is situation when unexpected error happened and it reports and call to shutdown
    - Requires [Name of error, Scope name] in extraArgs
        
  Returns: None
        
  """
```

> This format can be generated for most of the time using [autoDocstring - Python Docstring Generator](https://marketplace.visualstudio.com/items?itemName=njpwerner.autodocstring) VS Code extension by [Nils Werner](https://marketplace.visualstudio.com/publishers/njpwerner)


- Doc String will be rendered as markdown so be cautious. 

> For example: `#` in Markdown will render heading but you could have used it as list bullet. That is why `-` is told above to use for multiline. 