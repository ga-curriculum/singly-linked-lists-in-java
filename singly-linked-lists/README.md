<h1>
  <span class="headline">Singly Linked Lists in Java</span>
  <span class="subhead">Singly Linked Lists</span>
</h1>

**Learning objective:** By the end of this lesson, you'll be able to describe a singly linked list data structure.

## Limitations of Arrays
Arrays and Linked lists are the two ways of sequentially organizing the data in the memory. Though Arrays are versatile data structures to represent a list of data items, they have certain limitations. 

- Array size is static. Here, static doesn't mean that we cannot decide the size at the run time, but we cannot change it once the size is decided.
- Memory utilization is inefficient in the array. For example, if the size of the array is 6, and the program uses only of 3 elements only then the rest of the space will be unused.

Linked lists overcome these limitations.

## Singly linked lists
Linked list is a linear data structure that includes a series of connected nodes. Linked list can be defined as the nodes that are randomly stored in the memory. A node in the linked list contains two variables:
- One **data** variable to store a value.
- One **reference** variable containing the reference to the next node.
The last node of the list contains a pointer to the null. 

Since there is only one reference node in each node, there is only one possible connection to another node. Hence, this data structure is also called as a **singly linked list**.

### Characteristics of a singly linked list data structure
1. A singly linked list contains a reference to its first node - the **head** node.
2. Nodes in a singly linked list can be accessed by programmatically traversing in one direction only - from the head node to the desired node.

![Structure of a singly linked list showing the next references and the head node](./assets/SLL.png)

## Common singly linked list operations
- **Insert** : Adds a node at the beginning, end, or any position.
- **Delete** : Removes a node at the beginning, end, or any position.
- **Traverse** : Accesses nodes sequentially.
- **Search**: Finds a node in the list.

## Time complexity of singly linked lists
- **Inserting or deleting a node at the beginning**: To insert or delete a node at the starting of the singly linked list, we will create or remove a node respectively, The references in the new head node and the reference to the head node in the linked list need to be updated.  So, the time complexity is not proportional to the size of the list. The time complexity would be a constant O(1).
- **Inserting or deleting a node at the end**: To insert or delete a node at the end of the singly linked list, we have to traverse the whole list. If the linked list consists of n nodes, then the time complexity would be O(n).
- **Inserting or deleting a node in the middle**: To insert  a node in the middle of a singly linked list, we have to traverse to that position. Even though, we do not have to perform any kind of shifting, but we have to traverse to n/2 position. The time taken is proportional to the n number of elements, and the time complexity for the average case would be O(n).
- **Space complexity**: In all these operations, there is no need to create any additional memory space to realise them. Hence, the space complexity of these operations are constant O(1).

## Final reflections
- Arrays and singly linked lists are ways to organize data sequentially in memory. However, arrays have limitations, such as static size and inefficient memory utilization when partially filled. Linked lists address these by dynamically allocating memory.
- A singly linked list is a series of nodes with each containing a data variable to store a value, and a reference variable pointing to the next node.
- Traversal is unidirectional, starting from the head node.



