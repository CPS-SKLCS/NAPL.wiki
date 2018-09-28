The object-oriented part of NAPL is shown below:


### class
Classes are an expanded concept of data structures: like data structures, they can contain data members, but they can also contain functions as members.

An object is an instantiation of a class. In terms of variables, a class would be the type, and an object would be the variable.

Classes are defined using keyword "class", with the following syntax:

```napl
class class_name : base_class1, base_class2... {
    access_specifier_1 member1
    access_specifier_2 member2
}
```
In this example, class_name is a valid identifier of the class to be defined. The body of the declaration can contain members, which can either be data or function declarations, and access specifiers, which can be added optionally.

Classes have the same format as plain data structures, except that they can also include functions and have these new things called access specifiers. An access specifier is one of the following three keywords: private or public. 

Moreover, the class names after the colon means this class extends from the classes declared behind the colon. On the top of inheritance mechanism, the NAPL also shows the feature of polymorphism:
```napl
class A{
  public int a = 0
  def public getA() -> int{
    return this.a 
  }
  def public setA(int a){
    this.a = a
  } 
}

class B:A{	
  def public getA() -> int{
    return this.a + 2
  }
}

def main()->int{
  A a = new B()
  print(a.getA())
  # the output is 2
}
```
Output of the code is 2, which means object "a" of type "A" calls the function defined in class "B".

#### Constructors
Classes can include a special function called constructor:
```c++
def __init__(parameters){
    statements
}
```
The constructor is called in the initialization process of objects.

#### Keyword "this"
The keyword "this" represents a pointer to the object when its member function is being executed. It is used within a class's member function to refer to the object itself.

Here is an example:
```napl
class A : B{
    public int i
    private C c
    def __init__(int i, C c) {
        this.i = i
        this.c = c
    }
    def sum(list<int> l) -> int{
        int sum = 0
        for int i in l {
            sum = sum+i
        }
        return sum
    }
}
```

#### Templates
We can use class templates that use template parameters as types. For example:
```napl
class A<T> : list<int> {
    public T t
    def func(T t){
        t = new T()
    }
}
```
If we want to declare and initiate such an object, we can use the following statement:
```sdn
A<Node> a = new A<Node>()
```
Declare the template type in "<>" to declare an templated object.
