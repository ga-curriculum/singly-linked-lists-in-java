<h1>
  <span class="headline">[tktk Headline]</span>
  <span class="subhead">Instructor Guide</span>
</h1>

## Solution to independent practice exercise
```java
class Node {
    int data;
    Node next;

    // Constructor
    Node(int data) {
        this.data = data;
        this.next = null;
    }
}

public class ReverseLinkedList {
    // Method to reverse a singly linked list using arrays
    public static Node reverseLinkedListUsingArray(Node head) {
        if (head == null) return null;

        // Step 1: Store linked list elements in an array
        int size = 0;
        Node temp = head;
        while (temp != null) {
            size++;
            temp = temp.next;
        }

        int[] arr = new int[size];
        temp = head;
        int i = 0;
        while (temp != null) {
            arr[i++] = temp.data;
            temp = temp.next;
        }

        // Step 2: Reverse the linked list by rebuilding it from reversed array
        Node newHead = new Node(arr[size - 1]);
        Node current = newHead;
        for (i = size - 2; i >= 0; i--) {
            current.next = new Node(arr[i]);
            current = current.next;
        }
        return newHead;
    }

    // Method to print the linked list
    public static void printLinkedList(Node head) {
        Node temp = head;
        while (temp != null) {
            System.out.print(temp.data + " -> ");
            temp = temp.next;
        }
        System.out.println("null");
    }

    // Main method for testing
    public static void main(String[] args) {
        // Creating the linked list: 1 -> 2 -> 3 -> 4 -> null
        Node head = new Node(1);
        head.next = new Node(2);
        head.next.next = new Node(3);
        head.next.next.next = new Node(4);

        System.out.println("Original Linked List:");
        printLinkedList(head);

        Node reversedHead = reverseLinkedListUsingArray(head);

        System.out.println("Reversed Linked List:");
        printLinkedList(reversedHead);
    }
}
```
### Output:
For a linked list with elements 1 -> 2 -> 3 -> 4 -> null:

```
Original Linked List:
1 -> 2 -> 3 -> 4 -> null
Reversed Linked List:
4 -> 3 -> 2 -> 1 -> null
```
This approach utilizes arrays to temporarily hold the data, allowing for the reversal and reconstruction of the linked list.