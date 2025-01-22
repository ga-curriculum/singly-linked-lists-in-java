<h1>
  <span class="headline">Singly Linked Lists in Java</span>
  <span class="subhead">Singly Linked List Implementation</span>
</h1>

**Learning objective:** By the end of this lesson, you'll be able programmatically implement a singly linked list data structure in Java.

## Defining Node class for a singly linked list

The `Node` class design serves as the foundation of a singly linked list data structure. The node of a singly linked list must have one data item and one reference item to the next node.

```java
public class Node {
    int data;        // Data stored in the node
    Node next;       // Reference to the next node

    // Constructor
    public Node(int data) {
        this.data = data;
        this.next = null;
    }
}
```
## Defining Singly linked list class and it's components
A singly linked list class can have the following components:
- **Attributes**: 
  - A **head** node that is the first node of the singly linked list.
- **Methods**:
  - A **constructor** method that initializes the head node to `null`.
  - A method to **insert a node at the beginning** of the singly linked list and make it the new head node.
  - A method to **insert a node at the end** of the singly linked list.
  - A method to **insert a node at a specific position** in the middle of the singly linked list.
  - A method to **delete a node at the beginning** of the singly linked list and make the next node as the new head node.
  - A method to **delete a node at the end** of the singly linked list.
  - A method to **delete a node at a specific position** in the middle of the singly linked list.
  - A **traverse** method to sequentially read all the data in the singly linked list without deleting them.
  - A **search** method to search and find a specific data item inside the singly linked list.
  - A **size** method to ascertain the number of nodes in the singly linked list at any time during the program run.

```java
class SinglyLinkedList {
    private Node head; // Points to the first node in the list
    private int size; // tracks the size of the linked list

    // Constructor method
    public SinglyLinkedList() {
        this.head = null;
        this.size = 0;
    }
    
    // Method to insert a node at the beginning of the singly linked list and make it the new head node.\
    public void insertAtBeginning(int data) {
    Node newNode = new Node(data);
    newNode.next = head;
    head = newNode;
    size++
    }

    // Method to insert a node at the end of the singly linked list
    public void insertAtEnd(int data) {
    Node newNode = new Node(data);
    if (head == null) {
        head = newNode;
        return;
      }
    Node temp = head;
    while (temp.next != null) {
        temp = temp.next;
      }
    temp.next = newNode;
    size++
    }

    // Method to insert a node at a specific position in the middle of the singly linked list
    public void insertAtPosition(int data, int position) {
    Node newNode = new Node(data);
    if (position == 0) {
        insertAtBeginning(data);
        return;
      }
    Node temp = head;
    for (int i = 0; i < position - 1 && temp != null; i++) {
        temp = temp.next;
      }
    if (temp == null) {
        throw new IndexOutOfBoundsException("Position out of bounds");
      }
    newNode.next = temp.next;
    temp.next = newNode;
    size++
    }

    // Method to delete a node at the beginning of the singly linked list and make the next node as the new head node
    public void deleteFromBeginning() {
    if (head == null) {
        System.out.println("List is empty.");
        return;
      }
    head = head.next;
    size--
    }

    // Method to delete a node at the end of the singly linked list
    public void deleteFromEnd() {
    if (head == null) {
        System.out.println("List is empty.");
        return;
      }
    if (head.next == null) {
        head = null;
        return;
      }
    Node temp = head;
    while (temp.next.next != null) {
        temp = temp.next;
      }
    temp.next = null;
    size--
    }

    // Method to delete a node at a specific position in the middle of the singly linked list
    public void deleteAtPosition(int position) {
    if (head == null) {
        System.out.println("List is empty.");
        return;
      }
    if (position == 0) {
        deleteFromBeginning();
        return;
      }
    Node temp = head;
    for (int i = 0; i < position - 1 && temp.next != null; i++) {
        temp = temp.next;
      }
    if (temp.next == null) {
        throw new IndexOutOfBoundsException("Position out of bounds");
      }
    temp.next = temp.next.next;
    size--
    }

    // Traverse method to sequentially read all the data in the singly linked list without deleting them
    public void traverse() {
    Node temp = head;
    while (temp != null) {
        System.out.print(temp.data + " -> ");
        temp = temp.next;
      }
    System.out.println("null");
    }

    // Search method to search and find a specific data item inside the singly linked list
    public boolean search(int key) {
    Node temp = head;
    while (temp != null) {
        if (temp.data == key) {
            return true;
        }
        temp = temp.next;
      }
    return false;
    }

    // Size method to ascertain the number of nodes in the singly linked list at any time during the program run
    public int getSize() {
      return this.size
    }
}
```

## Demo of a singly linked list
Now, lets look at how we can with the newly created singly linked list class.

```java
public class SinglyLinkedListDemo {
    public static void main(String[] args) {
        SinglyLinkedList list = new SinglyLinkedList();

        // Inserting elements
        list.insertAtEnd(10);
        list.insertAtEnd(20);
        list.insertAtBeginning(5);
        list.insertAtPosition(15, 2);

        // Traversing the list
        System.out.println("Linked List:");
        list.traverse();

        // Searching for an element
        System.out.println("Is 15 in the list? " + list.search(15));

        // Deleting elements
        list.deleteFromBeginning();
        list.deleteFromEnd();
        list.deleteAtPosition(1);

        // Traversing again
        System.out.println("Linked List after deletions:");
        list.traverse();
    }
}
```

## Independent practice
(15 min)

Implement a java function to reverse a singly linked list using an array to temporarily hold data.