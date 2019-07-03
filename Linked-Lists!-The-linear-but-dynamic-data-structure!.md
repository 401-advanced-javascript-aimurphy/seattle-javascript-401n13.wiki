### What it is:
A data structure! It is sequential, dynamic (meaning it can adapt and change and will not lock up blocks of memory like an array) and therefore a bit scattered; great for adding and removing large segments.
### What it is not:
It is not an array; static, fixed and contiguous; terrible for fine-point searches.

### 2 Flavors and their Anatomy 
*(new, but not necessarily better, graphics to come):*

***
![2 types of linked lists from https://medium.com/basecs/whats-a-linked-list-anyway-part-1-d8b7e6508b9d](https://miro.medium.com/max/1050/1*AeMDLFUjR0w0J4n8CP4H6g.jpeg)
Linked lists come in two flavors: SINGLY and DOUBLY. Singly means they are singly linked--the relationship is unidirectional and each node only knows where to go next and nothing about the previous node.
Doubly linked lists contain nodes that have information on both directions: who its neighbors are on either side of its position in the list.
![parts of the node from https://medium.com/basecs/whats-a-linked-list-anyway-part-1-d8b7e6508b9d](https://miro.medium.com/max/1050/1*K0_eV07tJtKQSVGKfP18bw.jpeg)
Each node in the list is made up of 2 parts: 1. some data, and 2. a reference to its neighbor (the next in sequence if it is singly linked, and both if doubly). If it it the HEAD it will only know the next, and if it is the tail, the next will actually be pointing to a null value to signify the end of the list.
But there are always exceptions! See the circular linked list? More on that later.
***

### Growing a Linked List and a bit on Big O Notation
In a nutshell, Big O refers to how quickly things will run (...relative to the input, as the input grows).

More on that at [Interview Cake](https://www.interviewcake.com/article/java/big-o-notation-time-and-space-complexity), but for now, grow that list!
***
![growing lists from https://medium.com/basecs/whats-a-linked-list-anyway-part-2-131d96f71996](https://miro.medium.com/max/1050/1*Jy5tjwrMdtpGl2ceq4f94A.jpeg)

TO BE CONTINUED
Growing the easy way... From the  beginning! O(1)

Growing the hard way... From anywhere else. O(n)
![O(n) from CF](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/images/LLInsert2.PNG)
***
Resources:
[Code Fellows](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/singly_linked_list.html)
[Medium: What's A Linked List Anyway? Pts 1&2](https://medium.com/basecs/whats-a-linked-list-anyway-part-1-d8b7e6508b9d)