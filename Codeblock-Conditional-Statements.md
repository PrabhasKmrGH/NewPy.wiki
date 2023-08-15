# NewPy Wiki

## Coding Styles and Flexibility: Conditional Statement's Codeblock structure
NewPy understands that developers have diverse preferences when it comes to coding styles. To cater to this diversity, NewPy introduces a flexible system that allows developers to choose the coding style that suits them best. Whether you want to use our indentation-based syntax, or like Python-style syntax, or just want to bundle them with curly braces, NewPy has you covered.

<br/>

***

### Available Coding Styles

#### Single-line

<br/>

##### _Python-Style Syntax (Prefered & Recommended)_

> Here we write condition keyword and condition, separated by `n` number of spaces `' '`. Then we put a colon and any statement(s) after it in the same line will be executed.

```python
if x > 0: print('Positive')

else: print('Non-positive')
```

<br/>

<br/>

##### _Indentation-Based Syntax_

> Here we write condition keyword, condition and statement(s) separated by `n` number of spaces `' '` in the same line. Those statement(s) in the same line will be executed.

```python
if x > 0 print('Positive')

else print('Non-positive')
```

<br/>

<br/>

<br/>

#### Multi-line

<br/>

##### _Indentation-Based Syntax (Prefered & Recommended)_

> Here we write the condition keyword and condition separated by `n` number of spaces `' '` in the first line. Then we write all statement(s) below them with a fixed number of indentations.

```python
if x > 0 

    print('Positive')


else 
    
    print('Non-positive')
```
<br/>

<br/>

##### _Python-Style Syntax_




> Here we write the condition keyword and condition separated by `n` number of spaces `' '` and put `:` at the end in the first line. Then we write all statement(s) below them with a fixed number of indentations.


```python
if x > 0: 

    print('Positive')


else:
    
    print('Non-positive')
```


<br/>

<br/>


##### _Curly Braces Syntax_

> In the first line we write the condition keyword and then condition, separated by `n` number of spaces `' '`. After that, either on the same line or any below line, we open the codeblock by `{`  and close it by `}`. Everything inside will be executed. Note unlike C style condition is not required to put in `()` but the programmer can do it if s/he wishes to.  

```python
if x > 0 
    {
    print('Positive')
}

else {
    
    print('Non-positive')
}
```

<br/>

<br/>

<br/>

#### Spetial Types

##### _If else in one line with colon (Recommended when >1 statements are present)_

> Here we write `if` keyword and condition, separated by `n` number of spaces `' '`. Then we put a colon and any statement(s) after it in the same line will be executed untill `else` keyword is encountered from where `else` codeblock will start. After `else` keyword we put colon to seperate statement(s) from `else`. After colon all statement(s) in the same line will be executed when `else` is insstructed to run. 

```python
if x > 0: print('Positive') else: print('Non-positive')
```

<br/>

<br/>

##### _If else in one line (Recommended when only 1 statement present)_

> Here we write `if` keyword and condition, separated by `n` number of spaces `' '`. Then any statement(s) after it in the same line will be executed untill `else` keyword is encountered from where `else` codeblock will start and after `else` keyword all statement(s) in the same line will be executed when `else` is instructed to run. 

```python
if x > 0 print('Positive') else print('Non-positive')
```

TODO:1 - Add function return, range, function etc. cases here.

<br/>

<br/>



## How It Works
### Choosing Your Style
When you start coding in NewPy, you have the freedom to choose your preferred coding style. Whether you're a fan of clean indentation, prefer the explicitness of Python-style syntax, or find comfort in curly braces, NewPy empowers you to write code your way.

<br/>

### Readability Emphasis
While the syntax varies, one thing remains constant: the emphasis on readability. No matter the chosen style, NewPy encourages developers to structure their code in a clear and organized manner, making collaboration and maintenance a breeze.

<br/>

### Important Note
- Throughout this page, we used single-line statements as one statement only but it can have more than 1 statement separated by end statement character [TODO:2 - character]

- Note similar to `python` you don't have a fixed number of indentations. You can have multiple indentations as long as a single code block has the same indentation and nested code blocks have more than the parent code block's indentation. 


Next page: [Codeblock Loop Statements](Codeblock-Loop-Statements)
