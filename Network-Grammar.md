
### NAPL Network Statements
The network statements consist of three parts, the attribute statements, the graph statements and routing statements.
#### Attribute Statements
You can add a pre-defined attribute to an object which extends the **sdn_object** class.
The syntax is:
```napl
obj <- a b
```
- obj: the object that attribute is to be added into

- a: attribute name

- b: attribute value

Note: attribute should extend from the basic attribute class: **Attribute**

You can also get a attribute from any network object.

The syntax is: 
```napl
obj -> a
```
- obj: the object with network attributes

- a: the attribute name

This expression returns the value of network attribute.

The attribute can also be updated easily:
```napl
obj -> a = b
```
- obj: the object with network attributes

- a: the attribute name

- b: the attribute value


Here is an example:
```napl
# define an attribute
class A : Attribute {
    string name = "A"
    # override the get_name function
    def get_name() -> string{
        return name
    }
    public int value
    def __init__(int value){
        this.value = value
    }
    ...
}
# define a object where the attribute can be added

class O : sdn_object {
    ...
}

def main()->int{
    # define a object o
    O o = new O()
    
    # add attribute
    o <- A 1
    
    # get attribute
    int value = o -> A
}
```

#### Graph Statements

You can get the residual graph after removing the specified network components with the following statement:

```napl
g ~ objs
```

- g: graph topology

- objs: collections of network objects, including Node, Link and Service

For example:

```napl
Graph new_graph1 = g ~ nodeA
Graph new_graph2 = g ~ linkA
Graph new_graph3 = g ~ serviceA
```

You can also get the maximum sub-graph satisfying certain given constraints:

```napl
g ~ cons
```
- g: graph topology

- cons: collection of constraints

For example:

```napl
Graph new_graph1 = g ~ Delay < 2
Graph new_graph2 = g ~ Delay > 2.2 and HopCount < 3
```

#### Routing Statements

Declarative routing statements describe domain-specific requirements in the form of demands that specify the properties of the target path.

The syntax of routing statements:

```napl
dmd ::= n -> n [min w] [where cons]
find_path <dmds> in G [with f]
```
- dmd: network demand
- n: network node
- w: weight calculation function
- cons: collection of function
- dmds: collection of network demands
- G: graph topology
- f: algorithmic function

The example is shown as follow:
```napl
find_path <A -> B min func_weight where cons> in g with func_route
```

This example aims to find a path from node A to node B in graph topology g with algorithm func_route and optimization objective func_weight.

