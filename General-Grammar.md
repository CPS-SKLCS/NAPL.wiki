The general grammar of NAPL is shown below:

#### Structure of NAPL Program
Here is a simple example of NAPL:
```napl
# my first program in NAPL
def main()->int
{
    print("Hello NAPL!")
}
```
Here is the compiled result:
```c++
#include "utils.h"
#include <memory>
// my first program in NAPL
int main(){
    print("Hello NAPL!");
}
```

Let's go through this program line by line:

##### Line1:
```napl
# my first program in NAPL
```
*#* for comment means the same as *//* in c++ and only one-line comment is allowed.

The comment line will be translated to c++ file directly

##### Line2:
```napl
def main()->int
```
This line defines the function whose name is **main***. The return type of **main** function is an integer. The parameter set of main function is empty.

***main** function should appear exactly once in NAPL.

##### Line 3 and 5:
```napl
{ and }
```

The open brace indicates the beginning of main's function definition and the closing brace means the end of function definition.

##### Line 4:
```napl
print("Hello World!")
```
This line is a statement, which uses the function defined in internal library and print the string.


#### Constants
The NAPL constants include the number constants, the Boolean constants and the string constants.
```napl
# number constants
1
1.01

# boolean constants
true
false

# string constants
"Hello SPL!"
```

#### Variables and Types
##### Identifiers
A valid identifier is a sequence of one or more letters, digits, or underscore characters (_). Spaces, punctuation marks, and symbols cannot be part of an identifier. In addition, identifiers shall always begin with a letter. 

NAPL uses a number of keywords to identify operations and data descriptions; therefore, identifiers created by a programmer cannot match these keywords. The standard reserved keywords that cannot be used for programmer created identifiers are:

```napl
and, map, elif, set, return, string, int, in, None, private, else, break, Link, pass, not, path, bool, new, class, __init__, if, assert, False, service, for, constraint, float, static, list, Node, public, while, continue, del, graph, import, True, or, def
```
##### Types
- Fundamental Types
    - int
    - bool
    - float
    - string

- Collection Types
    - list
    - set
    - map

- Class

- Network Types
    - Node
    - Link
    - Path
    - Service
    - Graph

##### Declaration and Initialization of Variables
```napl
# you can use the #-start line as a comment, the compiler will omit them
# and it will be moved to the compiled C++ code without any changes

# declare an int variable, whose name is i
int i

# declare a variable 'a' of A class
A a

# declare a variables of different types
float f
string s
bool b

# declare network-related objects
Node n
Link l
graph g

# you can initiate the variables with the following expression:

int a = 0
float b = 0.0
Node n = new Node()
...
```

#### Statements and Flow Control
A simple NAPL statement is each of the individual instructions of a program, like the variable declarations and expressions seen in previous sections. They always start with a new line, and are executed in the same order in which they appear in a program.

But programs are not limited to a linear sequence of statements. SPL provides flow control statements that serve to specify what has to be done by our program, when, and under which circumstances.

Many of the flow control statements explained in this section require a generic (sub)statement as part of its syntax. This statement may either be a simple NAPL statement, such as a single instruction, or a compound statement. A compound statement is a group of statements, but all grouped together in a block, enclosed in curly braces: {}:
```c++
{ 
    statement1 
    statement2
    statement3
} 
```
The entire block is considered as a single statement (composed itself of multiple sub-statements). Whenever a generic statement is part of the syntax of a flow control statement, this can either be a simple statement or a compound statement.

#### Selection Statements
The **if** keyword is used to execute a statement or block, if, and only if, a condition is fulfilled. Its syntax is:
```python
if condition
    statement 
elif condition 
    statement
else
    statement
```


#### Loops
Loops repeat a statement a certain number of times, or while a condition is fulfilled. They are introduced by the keywords while and for.

##### While-loop
The simplest kind of loop is the while-loop. Its syntax is:
```python
while expression
    statement
```

##### For-loop
The for loop is designed to iterate a number of times. Its syntax is:
```python
for type identifier in iterable
    statement
```
- iterable: iterable objects
this loop make identifier to iterate over every element in the iterable object

#### Jump Statements
Jump statements allow altering the flow of a program by performing jumps to specific locations.
##### Break Statement
```python
break
```
##### Continue Statement
```python
continue
```

#### Functions
Functions allow to structure programs in segments of code to perform individual tasks.

In NAPL, a function is a group of statements that is given a name, and which can be called from some point of the program. The most common syntax to define a function is:

```napl
def name(parameter1, parameter2, ...) -> type {
    statements
}
```
- name: the function name
- parameters (as many as needed): Each parameter consists of a type followed by an identifier, with each parameter being separated from the next by a comma. 
- type: the type of return value.

the function should include a return value:
```c++
return expression
```

##### Function without Return Type
```c++
def name(parameters){
    statement
}
```


#### Containers

Containers include the list, set and map. They can be initiated with the following methods:
```napl
list<int> l_1 = [1,2,3]
set<int> s = {1,2,3}
map<int, int> m = {1:2,2:4}
```

It is easy to get and set items from containers:
```napl
int 1 = l_1[0]
int v = m[2]
```

### Compound-For Statement
you can use compound-for statement to build a collection object quickly.

The syntax of compound-for statement is shown below:
```c++
expression for identifier in collection
```
expression: every item in the collection will run the expression

identifier: declare a identifier which will be used int the expression

collection: the collection that contains items

Here is some of the examples:

```c++
list<int> l_2 = [2*i for i in l_1]
```
you can also use it to filter items:
```c++
list<int> l_3 = [2*i for i in l_2 if i > 2]
```