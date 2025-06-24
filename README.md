
```markdown
# C++ Data Structures Implementation

This project provides clean, modular implementations of fundamental data structures in C++ — namely **Linked List**, **Stack**, and **Queue**. It is designed to offer educational insight into how these structures work under the hood without relying on STL.

---

## 📦 Features

- Singly Linked List with insertion and deletion
- Stack using arrays and pointers
- Queue using arrays and front-rear pointer logic
- C++ class-based design with separation of interface (`.h`) and implementation (`.cpp`)
- Windows Visual Studio project setup

---

## 🗂 Project Structure

```

.
├── UserLinkedList/
│   ├── LinkedList.cpp         # Logic for linked list operations
│   ├── LinkedList.h           # Interface for linked list
│   └── UserLinkedList.cpp     # Main driver program for linked list
├── UserStack/
│   ├── Stack.cpp              # Stack class implementation
│   ├── Stack.h                # Stack class interface
│   └── UserStack.cpp          # Main driver program for stack
├── UserQueue/
│   ├── Queue.cpp              # Queue implementation logic
│   ├── Queue.h                # Interface for queue
│   └── UserQueue.cpp          # Driver program for queue

````

---

## 🔧 Build Instructions

### 🖥 Requirements

- C++17 or later
- Visual Studio or any C++ IDE (like Code::Blocks or CLion)
- CMake (optional, for cross-platform building)

### 💡 Compile & Run

You can compile any module using g++:

```bash
g++ UserLinkedList/UserLinkedList/LinkedList.cpp UserLinkedList/UserLinkedList/UserLinkedList.cpp -o linkedlist
./linkedlist
````

Repeat similarly for Stack or Queue by pointing to respective files.

---

## 📘 Usage Examples

### Linked List

```cpp
LinkedList list;
list.insert(10);
list.insert(20);
list.remove(10);
list.display();
```

### Stack

```cpp
Stack s;
s.push(5);
s.pop();
s.peek();
```

### Queue

```cpp
Queue q;
q.enqueue(1);
q.dequeue();
q.display();
```

---

## 🎯 Learning Goals

This project aims to:

* Reinforce understanding of pointer manipulation
* Build data structures from scratch
* Understand stack/heap memory usage
* Prepare for technical interviews

---
