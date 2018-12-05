# Linked List

``Jordon Cotton``

``s188044``

``Code Design and Data Structure``

``Prog101``

## Requirements Documentation

**1**. Description of problem

**Name**: Linked List

**Problem statement**:

- You are tasked with creating a Linked List class, complete with Iterators.

**Problem Specification**:

```cpp

- pushfront(value) - add a new value to the front of the list
- pushBack(value) - add a new value to the end of the list
- insert(iterator, value) - add a new value one-past the specified iterator location
- begin() - return an iterator to the first element
- end() - return an iterator to a null element
- first() - return the first elements by value, assert if no elements
- last() - return the last elements by value, asset if no elements
- count() - return how many elements exists in the list
- erase(iterator) - remove an element by its iterator
- remove(value) - remove all elements with matching value
- popBack() - remove the last element
- popFront() - remove the first element
- empty() - return a Boolean, true if the list is empty, false otherwise
- clear() - remove all elements from the list

```

## 1.1 Input Information

- N/A

## 1.3 Output Information

- The output will be having to design a solution to allow nodes to be added, moved, removed and destroyed them. You should then have the outcome of either a empty table of nodes that were removed properly or nodes on the table that can be moved around and removed properly with no errors.

## 1.4 User Interface Information

``![User Interface gif] - N/A``

### **1**. System Architecture Description

![alt text] ()

### **2**. Information about the objects

#### *Class Information*

- **Name**: *operator==(const Iterator``<I>``&);*

- **Description**: If current is something else then return true, else return false.

- **Type**: ```const bool```

## Class Attributes

- **Name**: *operator!=(const Iterator``<I>``&);*

- **Description**: If current is something else then return true, else return false.

- **Type**: ```const bool```

```cpp

- Name: initializedList

- Description: Set in the function first and last will be assigned to nullptr. Count is assigned to 0.

- Type: void
  
```

- **Name**: ``isEmptyList``

- **Description**: If count is equal to zero, return true, else return false.

- **Type**: ``const bool``

```cpp

- Name: print

- Description: NodeType pointer to start then set assigned to this iterated to first. int i assigned to one. While start not equal to last. Inside the function print cout "I" and start iterated to data.  Start assigned to start iterated to next and incremented plus to continue.

- Type: const void
  
```

- **Name**: ``length``

- **Description**: Return the count of the length.

- **Type**: ``const int``

```cpp

- Name:destroyList

- Description: NodeType pointer to start assigned to this Iterated to first.  Start assigned to start Iterated to next.  NodeType pointer to trail assigned to this Iterated to first.  While trail is not equal to last.  In the while function it will delete the trail the trail will be assigned to start.  Start will be assigned to start Iterated to next. Count will decrement.

- Type: void
  
```

- **Name**: ``front``

- **Description**: return the first Iterated to info.

- **Type**: ``L``

```cpp

- Name: back

- Description: return the flast Iterated to info.

- Type: L
  
```

- **Name**: ``search(const L&) = 0``

- **Description**: search through the list to Iterate through.

- **Type**: ``virtual bool``

```cpp

- Name: insertFirst(const L&) = 0;

- Description: In the function, start is set assigned to the constructor.

- Type: virtual void
  
```

- **Name**: ``insertLast(const L&) = 0;``

- **Description**: In the function, last is set assigned to the constructor.

- **Type**: ``virtual void``

```cpp

- Name: deleteNode(const L&) = 0;

- Description: In the function it will delete the node type of int.

- Type: virtual void
  
```

- **Name**: ``begin``

- **Description**: Iterates to pointer node and set assigned to the new Iterator of first and then returns a node.

- **Type**: Iterator``<L>``

```cpp

- Name: end

- Description: Iterates to pointer node and set assigned to the new Iterator of last and then returns a node.

- Type: Iterator<L>
  
```

- **Name**: copyList(const list``<L>``&);

- **Description**: first is assigned to other and last is assigned to other.

- **Type**: ``void``

```cpp

- Name: count

- Description: Set equal to zero and will Iterate through as a increment for Iterator.

- Type: int

```
