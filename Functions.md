## Functions

Functions are similar to variables in that you can assign a name to a piece of code  
They can have zero to many inputs, and an optional output  
There are two important concepts to remember about functions:
   * How to define them
   * How to call/invoke them

```python
# Function definition
def square(x):
  return x * x

# Function invocation
input = 3
input_squared = square(input)
```

In python, indentation is very important  
Other languages, like C/C++ or Java use curly braces '{}' to denote when functions start and end  
```java
int square(int x) {
    return x * x;
}
```

In python, the function definition lasts as long as you keep the line indented  