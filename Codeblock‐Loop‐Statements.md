# NewPy Wiki

## Loop Types and Coding Styles

In NewPy, you have the flexibility to choose from various loop types and coding styles that suit your preferences. Whether you prefer concise single-line loops or more elaborate multi-line loops, NewPy's versatile syntax has you covered. Explore the examples below to understand the different loop types available to you.

<br/>

***

### For Loop

#### Multi-line using 'in'

<br/>

##### _Indentation-Based Syntax (Preferred & Recommended)_

> Here we write `for` to indicate for loop then write the name of `local var` of the loop. Then we write `in` to tell the program that it takes 1 element at a time from the collection on the right side. From next line with fixed indentation, we write code block. Once indentation is over the code block is over too.

```swift
numbers = [1, 2, 3, 4, 5]

for num in numbers
    print(num)
```


<br/>

<br/>


##### _Python-Style Syntax_

> Here we write `for` to indicate for loop then write the name of `local var` of the loop. Then we write `in` to tell the program that it takes 1 element at a time from the collection on the right side. Finally, we put `:` and from next line with fixed indentation we write code block. Once indentation is over the code block is over too.

```python
numbers = [1, 2, 3, 4, 5]

for num in numbers:
    print(num)
```


<br/>

<br/>





##### _Curly bracket-Based Syntax_

> Here we write `for` to indicate for loop then write the name of `local var` of the loop. Then we write `in` to tell the program that it takes 1 element at a time from the collection on the right side. We then put `{`, either on the same line or any below lines, and write code block and then close it `}`. Everything inside `{}` is only in code block of loop.

```swift
numbers = [1, 2, 3, 4, 5]

for num in numbers {
    print(num)
}
```

<br/>

<br/>

<br/>


#### Multi-line using 'from'

<br/>

##### _Indentation-Based Syntax (Preferred & Recommended)_

> Here we write `for` to indicate for loop then write the name of `local var` of the loop. Then we write `from` to tell the program that it takes 1 element at a time from the collection on the right side. From next line with fixed indentation, we write code block. Once indentation is over the code block is over too.

```python
numbers = [1, 2, 3, 4, 5]

for num from numbers
    print(num)
```


<br/>

<br/>


##### _Python-Style Syntax_

> Here we write `for` to indicate for loop then write the name of `local var` of the loop. Then we write `from` to tell the program that it takes 1 element at a time from the collection on the right side. Finally, we put `:` and from next line with fixed indentation we write code block. Once indentation is over the code block is over too.

```python
numbers = [1, 2, 3, 4, 5]

for num from numbers:
    print(num)
```


<br/>

<br/>





##### _Curly bracket-Based Syntax_

> Here we write `for` to indicate for loop then write the name of `local var` of the loop. Then we write `from` to tell the program that it takes 1 element at a time from the collection on the right side. We then put `{`, either on the same line or any below lines, and write code block and then close it `}`. Everything inside `{}` is only in code block of loop.

```swift
numbers = [1, 2, 3, 4, 5]

for num from numbers {
    print(num)
}
```

<br/>

<br/>

<br/>


#### Single-line with 'in'

<br/>

##### _Indentation-Based Syntax (Preferred & Recommended)_

> Here we write `for` to indicate for loop then write the name of `local var` of the loop. Then we write `in` to tell the program that it takes 1 element at a time from the collection on the right side. Finally, we write statement(s). All in same line. Every statement(s) in that line will be executed.

```swift
numbers = [1, 2, 3, 4, 5]

for num in numbers print(num)
```


<br/>

<br/>


##### _Python-Style Syntax_

> Here we write `for` to indicate for loop then write the name of `local var` of the loop. Then we write `in` to tell the program that it takes 1 element at a time from the collection on the right side. Finally, we put`:` and we write statement(s). All in same line. Every statement(s) in that line will be executed.

```python
numbers = [1, 2, 3, 4, 5]

for num in numbers: print(num)
```

<br/>

<br/>

<br/>


#### Single-line with 'from'

<br/>

##### _Indentation-Based Syntax (Preferred & Recommended)_

> Here we write `for` to indicate for loop then write the name of `local var` of the loop. Then we write `from` to tell the program that it takes 1 element at a time from the collection on the right side. Finally, we write statement(s). All in same line. Every statement(s) in that line will be executed.

```swift
numbers = [1, 2, 3, 4, 5]

for num from numbers print(num)
```


<br/>

<br/>


##### _Python-Style Syntax_

> Here we write `for` to indicate for loop then write the name of `local var` of the loop. Then we write `from` to tell the program that it takes 1 element at a time from the collection on the right side. Finally, we put`:` and we write statement(s). All in same line. Every statement(s) in that line will be executed.

```python
numbers = [1, 2, 3, 4, 5]

for num from numbers: print(num)
```


<br/>

***

### While Loop

#### Multi-line

<br/>

##### _Indentation-Based Syntax (Preferred & Recommended)_

> Here we write `while` to indicate while loop then write the condition for the loop to check at the start every time. From next line with fixed indentation, we write code block. Once indentation is over the code block is over too.

```swift
while True
    print(num)
```


<br/>

<br/>


##### _Python-Style Syntax_

> Here we write `while` to indicate while loop then write the condition for the loop to check at the start every time. Finally, we put `:` and from next line with fixed indentation we write code block. Once indentation is over the code block is over too.

```python
while True:
    print(num)
```


<br/>

<br/>





##### _Curly bracket-Based Syntax_

> Here we write `while` to indicate while loop then write the condition for the loop to check at the start every time. We then put `{`, either on the same line or any below lines, and write code block and then close it `}`. Everything inside `{}` is only in code block of loop.

```swift
while True {
    print(num)
}
```

<br/>

<br/>

<br/>



#### Single-line

<br/>

##### _Indentation-Based Syntax (Preferred & Recommended)_

> Here we write `while` to indicate while loop then write the condition for the loop to check at the start every time. Finally, we write statement(s). All in same line. Every statement(s) in that line will be executed.

```swift
numbers = [1, 2, 3, 4, 5]

while num print(num)
```


<br/>

<br/>


##### _Python-Style Syntax_

> Here we write `while` to indicate while loop then write the condition for the loop to check at the start every time. Finally, we put`:` and we write statement(s). All in same line. Every statement(s) in that line will be executed.

```python
numbers = [1, 2, 3, 4, 5]

while num: print(num)
```


<br/>

***

### Do while Loop

#### Multi-line

<br/>

##### _Indentation-Based Syntax (Preferred & Recommended)_

> Here we write `do` to indicate do while loop. From next line with fixed indentation, we write code block. Once indentation is over the code block is over too. Finally on last line we write `while` and the condition for the loop to check after every iteration.

```swift
do
    print(num)

while True
```


<br/>

<br/>


##### _Python-Style Syntax_

> Here we write `do` to indicate do while loop and then put `:`. From next line with fixed indentation, we write code block. Once indentation is over the code block is over too. Finally on last line we write `while` and the condition for the loop to check after every iteration.

```swift
do:
    print(num)

while True
```


<br/>

<br/>





##### _Curly bracket-Based Syntax_

> Here we write `do` to indicate do while loop. We then put `{`, either on the same line or any below lines, and write code block and then close it `}`. Everything inside `{}` is only in code block of loop. Finally on last line we write `while` and the condition for the loop to check after every iteration.

```swift
do 
{
    print(num)
}

while True
```

<br/>

<br/>

<br/>



#### Single-line

<br/>

##### _Indentation-Based Syntax (Preferred & Recommended)_

> Here we write `do` to indicate do while loop. Then we write statement(s). Finally, we write `while` and the condition for the loop to check after every iteration. All in same line. Every statement(s) in that line will be executed.

```swift
do print(num) while True
```


<br/>

***

### Until Loop

> Until loop is reversed while loop. Here condition is checked, and negation of the result is used. 
```shell 
until x>4
```

> For example, above code will run until `x` is greater than `4` or will run as long as `x` is equal to or less than `4`.

> Note as Markdown code highlighting requires specifying language and `Bash` or `Shell` is only that supports `until` that is in markdown, to my knowledge, we write it in `shell`. But in `Shell` `True` is `true` so the latter is used. Even though we haven't decided which one represent `Boolean 1` we still raise caution to reader to not take as right keyword.

#### Multi-line

<br/>

##### _Indentation-Based Syntax (Preferred & Recommended)_

> Here we write `until` to indicate until loop then write the condition for the loop to check at the start every time. From next line with fixed indentation, we write code block. Once indentation is over the code block is over too.

```shell 
until true
    print(num)
```


<br/>

<br/>


##### _Python-Style Syntax_

> Here we write `until` to indicate until loop then write the condition for the loop to check at the start every time. Finally, we put `:` and from next line with fixed indentation we write code block. Once indentation is over the code block is over too.

```shell 
until true:
    print(num)
```


<br/>

<br/>





##### _Curly bracket-Based Syntax_

> Here we write `until` to indicate until loop then write the condition for the loop to check at the start every time. We then put `{`, either on the same line or any below lines, and write code block and then close it `}`. Everything inside `{}` is only in code block of loop.

```shell 
until true {
    print(num)
}
```

<br/>

<br/>

<br/>



#### Single-line

<br/>

##### _Indentation-Based Syntax (Preferred & Recommended)_

> Here we write `until` to indicate until loop then write the condition for the loop to check at the start every time. Finally, we write statement(s). All in same line. Every statement(s) in that line will be executed.

```shell
numbers = [1, 2, 3, 4, 5]

until num print(num)
```


<br/>

<br/>


##### _Python-Style Syntax_

> Here we write `until` to indicate until loop then write the condition for the loop to check at the start every time. Finally, we put`:` and we write statement(s). All in same line. Every statement(s) in that line will be executed.

```shell
numbers = [1, 2, 3, 4, 5]

until num: print(num)
```


<br/>

***

### Do until Loop

#### Multi-line

<br/>

##### _Indentation-Based Syntax (Preferred & Recommended)_

> Here we write `do` to indicate do until loop. From next line with fixed indentation we write code block. Once indentation is over the code block is over too. Finally on last line we write `until` and the condition for the loop to check after every iteration.

```shell
do
    print(num)

until True
```


<br/>

<br/>


##### _Python-Style Syntax_

> Here we write `do` to indicate do until loop and then put `:`. From next line with fixed indentation, we write code block. Once indentation is over the code block is over too. Finally on last line we write `until` and the condition for the loop to check after every iteration.

```shell
do:
    print(num)

until True
```


<br/>

<br/>





##### _Curly bracket-Based Syntax_

> Here we write `do` to indicate do until loop. We then put `{`, either on the same line or any below lines, and write code block and then close it `}`. Everything inside `{}` is only in code block of loop. Finally on last line we write `until` and the condition for the loop to check after every iteration.

```shell
do 
{
    print(num)
}

until True
```

<br/>

<br/>

<br/>



#### Single-line

<br/>

##### _Indentation-Based Syntax (Preferred & Recommended)_

> Here we write `do` to indicate do until loop. Then we write statement(s). Finally, we write `until` and the condition for the loop to check after every iteration. All in same line. Every statement(s) in that line will be executed.

```shell
do print(num) until true
```


<br/>

***

### For Loop with range of integer

> It follows for loop grammar. To get range of integers we can use `range()` or `..` or `to`. Following are all of the possible variation for range. 

```python
for i in range(5)
```

<br/>

```swift
for i in 0..5
```

<br/>

```python
for i in 0 to 5
```

<br/>

```python
for i from range(5)
```

<br/>

```python
for i from 0..5
```

<br/>

```python
for i from 0 to 5
```


<br/>

***

### For Loop with range of integers with custom Step

> We can also have range of integers from any 3 way with custom step. Except `range()` we can specify step by either `@` aka 'at the rate' or `with` + `step`. This is because `range` is to be used as normal function while other 2 are defined as operator in NewPy.

```python
for i in range(5,0,-2)
```

<br/>

```python
for i in 5..0 @ -2
```

<br/>

```python
for i in 5..0 with step -2
```

<br/>

```python
for i from 5 to 0 @ -2
```

<br/>

```python
for i from 5 to 0 with step -2
```

<br/>

```python
for i from 5..0 @ -2
```

<br/>

```python
for i from 5..0 with step -2
```

<br/>

<br/>



## How It Works


### Loop Flexibility

NewPy gives you the freedom to choose the loop type and coding style that best suits your programming style. Whether you prefer the conciseness of single-line loops or the clarity of multi-line loops, NewPy's syntax is designed to meet your needs.


<br/>

### Emphasis on Readability
No matter the chosen loop style, NewPy emphasizes code readability. Maintainability and collaboration are made easier with NewPy's consistent and well-structured loop structures.


<br/>

### Important Note
- Throughout this page, we used single-line statements as one statement only, but it can have more than 1 statement separated by end statement character [TODO:1 - character]

- Note similar to `python` you don't have a fixed number of indentations. You can have multiple indentations as long as a single code block has the same indentation and nested code blocks have more than the parent code block's indentation.
