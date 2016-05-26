**Stack Implementation Tips**

* Implementation can be done using linked list(benefit of scalability of stack but suffer overhead of pointers) and arrays(with top, capacity and list [])

* Infix to postfix conversion - lower precedence operators can’t reside over the higher one and also insert the precedence of the ( as -1. On encountering ), pop till you get ( and later pop it also.

* Always while poping and peeking, make sure that (! stack.isEmpty())

* While evaluation of the postfix expression - always use value2 - value1.

* While creating two stacks using same array the components of class are list[], top1, top2 and adjust the top1 and top2 with the proper push1 and push2 function.

* Reversal or Sorting of Stack - Idea is to use recursion and pop TOS and create a partially sorted or reversed stack on remaining, and then insert the TOS in reversed / sorted order.

* Stock span problem - It ask for greater integer before the current index value. Solution ask to push values if TOS > value else pop till TOS > value. Here we actually need index so instead of value we store index.

* Implementation of getMin() with stack in O(n) - maintain an auxiliary stack stack which hold the minimum till the current level of stack for each level.

* Implementation of stack using queue can be done making either push on pop operation costly and taking two queues. Insert element in queue such that it always comes at top using queue 2.

* If asked for implementation issue like merge(stack1 , stack2) in O(1) use linked list.

* For finding the next maximum and minimum kind of problems, store index of array.

* Finding maximum of minimum of every window size - this can be viewed as maximum rectangle fit in histogram. Idea is to find the previous and next minumum of each element and form a window in which the current element can be casted minimum.  

* Observation of BST is elements after the next maximum from the root should be larger than the next maximum. Set root to be INT_MIN and keep pushing till elements coming are less than TOS, when more comes, it means that it is the right child of some node. Pop TOS and set it root and keep doing this till all smaller entries are popped and then push the element. This element is next max of current root and we have started in right tree so no new element coming should be less than current..Now some root is set and if any element coming after that is less than the current root return false because we have see the next max(right tree root).

* Celebrity Problem : Using stack push all celebrities and then balance by popping two element and checking if one know other or not.

* Iterative DFS - We maintain a visited with each node, to avoid cycle. We take a node and then generate it all children and then push all those which have not been visited into stack. 

