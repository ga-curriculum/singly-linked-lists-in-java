<h1>
  <span class="headline">Singly Linked Lists in Java</span>
  <span class="subhead">References and Nodes</span>
</h1>

**Learning objective:** By the end of this lesson, you'll be able to:
- Differentiate between primitive variables and reference variables in Java.
- Describe a fundamental data structure unit called **node**.
- Implement a `Node` using Java code

## References variables in Java
Variables in Java are classified into **primitive** and **reference** variables.

|Aspects|Primitive variable|Reference variable|
|:---|:---|:---|
|**Value contained**|Contains the actual data in its memory location.|Contains the memory address (reference) of the actual data in its memory location.|
|**Associated data types**| Association limited to eight different data types in Java - `boolean`,`byte`,`char`,`short`,`int`,`long`,`float` and `double`.| Theoritically limitless association possibilities. Variables representing instances of classes (objects) are reference variables. They can be objects of in-built classes such as `Integer`, `String`, `Array`, etc. or objects of user defined classes.|
|**Memory size**| Size is fixed based on the data type declared. For example,an `int` variable consumes 32 bits whereas `long` variable consumes 64 bits.|Depends on the object being referred to and its contents. It can vary during runtime also.|
|**Memory Location**| The variable's value is stored in JVM's stack memory.| The actual object is stored in JVM's heap memory. The reference (heap memory address) is stored in JVM's stack memory.| 
|**Default value**|Based on variable type. For example, `int` variables default to `0`, `float` variables default to `0.0`, `boolean` variables default to `false`, and so on.| Defaults to `null` when there is no object to reference.|
|**Assignment behaviour**| Assignment operation using `=` copies the value from one variable to another. Both the variables will have their own copy of the value in two distinct memory locations after the operation.|Assignment operation using `=` copies the memory address of the object in one variable to another. Both the variables will point to the same copy of object in the heap after the operation.|
|**Comparison behaviour**| The boolean comparison operation using `==` checks if the value stored in both primitive variables are the same. | The boolean comparison operation using `==` checks if the memory location referenced by both reference variables is the same.|
|**Cross assignment**| References stored in reference variables cannot be assigned to any primitive variable type.| Values stored in primitive variables can be passed on to reference variables using wrapper classes.|

## Nodes in data structures
A node is a fundamental building block to construct complex data structures. It contains:
1. **Data**: One variable to hold a primitive data type value or an object.
2. **References**: At least one, if not, more reference variables to hold references of other nodes.

Nodes can be linked to other nodes using reference variables within them. This will enable us to realize linear, hierarchical, and other complex data structures.

## Node class implementation in Java
### Here is how a node class with single reference can be implemented in Java:
```java
public class SingleReferenceNode {
    int data;                       // Data stored in the node
    SingleReferenceNode next;       // Reference to the next node

    // Constructor
    public SingleReferenceNode(int data) {
        this.data = data;
        this.next = null;
    }
}
```
### Here is how a node class with multiple references (three child nodes in this case) can be implemented in Java:

```java
public class MultiReferenceNode {
    int data;                             // Data stored in the node
    MultiReferenceNode childNode01;       // Reference to a child node
    MultiReferenceNode childNode02;       // Reference to a child node
    MultiReferenceNode childNode03;       // Reference to a child node

    // Constructor
    public MultiReferenceNode(int data) {
        this.data = data;
        this.childNode01 = null;
        this.childNode02 = null;
        this.childNode03 = null;
    }
}
```

## Final reflections
 A node is a fundamental unit of a data structure that contains data and may link to other nodes. Nodes can be used as building blocks of many data structures such as linked lists, trees, stacks, and queues.
