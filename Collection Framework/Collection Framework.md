# Java Collections Framework Revision - Day 1

# 1. Collections Framework Overview

## What is Collections Framework?
Java Collections Framework (JCF) is a set of:
- Interfaces
- Classes
- Algorithms

used to store and manipulate groups of objects efficiently.

## Why do we need it?
Arrays have limitations:
- Fixed size
- Difficult insertion/deletion
- Limited utility methods

Collections solve these problems.

## Example

```java
ArrayList<Integer> list = new ArrayList<>();
list.add(10);
list.add(20);
```

## Interview Questions

### Q1. What is Java Collections Framework?
A framework consisting of interfaces, classes, and algorithms used to store and manipulate groups of objects.

### Q2. Why use Collections instead of arrays?
Because collections are dynamic and provide built-in functionality.

---

# 2. Interfaces, Classes and Algorithms

## Interfaces

Define WHAT operations are available.

Examples:

```java
List
Set
Queue
Map
```

## Classes

Provide actual implementation.

Examples:

```java
ArrayList
LinkedList
HashSet
HashMap
```

## Algorithms

Ready-made utility operations.

Examples:

```java
Collections.sort()
Collections.reverse()
Collections.max()
Collections.min()
```

## Example

```java
List<Integer> list = new ArrayList<>();
Collections.sort(list);
```

## Interview Questions

### Q1. Difference between Interface and Class?
Interface defines behavior, class implements behavior.

### Q2. Give examples of algorithms in Collections Framework.
Collections.sort(), reverse(), max(), min().

---

# 3. Iterable Interface

## What is Iterable?

Root interface of Collections Framework.

Provides:

```java
iterator()
```

## Why is it needed?

Allows collections to be used in enhanced for-loop.

Example:

```java
for(Integer num : list){
    System.out.println(num);
}
```

## Interview Questions

### Q1. What method does Iterable provide?
iterator()

### Q2. Why does enhanced for-loop work on collections?
Because collections implement Iterable.

---

# 4. Collection Interface

## What is Collection?

Extends Iterable.

Provides common methods:

```java
add()
remove()
contains()
size()
clear()
isEmpty()
```

## Example

```java
Collection<Integer> nums = new ArrayList<>();
nums.add(10);
```

## Interview Questions

### Q1. Difference between Iterable and Collection?
Iterable provides iteration, Collection provides storage operations.

### Q2. Name some methods of Collection.
add(), remove(), contains(), size().

---

# 5. List Interface

## What is List?

Extends Collection.

Features:
- Ordered
- Indexed
- Duplicates allowed

## Methods

```java
get()
set()
indexOf()
```

## Example

```java
List<String> names = new ArrayList<>();
names.add("Rahul");
names.add("Rahul");
```

Duplicates are allowed.

## Interview Questions

### Q1. Can List store duplicates?
Yes.

### Q2. Does List maintain insertion order?
Yes.

---

# 6. Iterator

## What is Iterator?

Used to traverse collection elements one by one.

## Creation

```java
Iterator<Integer> it = list.iterator();
```

## Important Methods

```java
hasNext()
next()
remove()
```

## Example

```java
Iterator<Integer> it = list.iterator();

while(it.hasNext()){
    System.out.println(it.next());
}
```

## Enhanced For Loop Internally

```java
for(Integer x : list)
```

works similarly to:

```java
Iterator<Integer> it = list.iterator();

while(it.hasNext()){
    Integer x = it.next();
}
```

## Safe Removal

```java
Iterator<Integer> it = list.iterator();

while(it.hasNext()){
    Integer num = it.next();

    if(num == 20){
        it.remove();
    }
}
```

## Interview Questions

### Q1. What is an Iterator?
An object used to traverse collection elements.

### Q2. Important Iterator methods?
hasNext(), next(), remove().

### Q3. Why use Iterator?
Works even for collections without indexing such as HashSet.

---

# 7. ArrayList

## What is ArrayList?

A dynamic array.

Internally backed by:

```java
Object[]
```

## Example

```java
ArrayList<Integer> list = new ArrayList<>();
```

## Important Methods

```java
add()
get()
set()
remove()
size()
```

## Size vs Capacity

### Size

Number of actual elements.

### Capacity

Internal storage available before resizing.

## Dynamic Resizing

When capacity becomes full:

1. New larger array is created.
2. Old elements are copied.
3. New element is inserted.

## Time Complexity

| Operation | Complexity |
|------------|------------|
| get() | O(1) |
| set() | O(1) |
| add() | O(1) amortized |
| contains() | O(n) |
| remove() | O(n) |
| insert() | O(n) |

## Why is get() O(1)?

Direct indexing using arrays.

## Interview Questions

### Q1. Is ArrayList synchronized?
No.

### Q2. Can ArrayList store primitives?
No, use wrapper classes.

### Q3. Difference between size and capacity?
Size = actual elements, Capacity = available storage.

### Q4. Why is get() O(1)?
Because ArrayList uses arrays internally.

---

# 8. Synchronization

## What is Synchronization?

Allows only one thread to access a critical section at a time.

## Why do we need it?

To prevent race conditions.

## Example

```java
public synchronized void increment(){
    count++;
}
```

## ArrayList vs Vector

| Feature | ArrayList | Vector |
|----------|----------|----------|
| Synchronized | No | Yes |
| Thread Safe | No | Yes |
| Faster | Yes | No |

## Interview Questions

### Q1. What is synchronization?
A mechanism that allows only one thread to access shared data at a time.

### Q2. Why is ArrayList faster than Vector?
Because ArrayList is not synchronized.

---

# 9. LinkedList

## What is LinkedList?

Stores elements as nodes connected together.

```text
10 -> 20 -> 30 -> null
```

## Node Structure

```java
class Node{
    int data;
    Node next;
}
```

Java actually uses Doubly Linked List:

```java
class Node{
    Node prev;
    int data;
    Node next;
}
```

## Special Methods

```java
addFirst()
addLast()
removeFirst()
removeLast()
```

## Example

```java
LinkedList<Integer> list = new LinkedList<>();

list.add(10);
list.add(20);
list.add(30);
```

## Time Complexity

| Operation | Complexity |
|------------|------------|
| get() | O(n) |
| addFirst() | O(1) |
| addLast() | O(1) |
| removeFirst() | O(1) |
| removeLast() | O(1) |

## ArrayList vs LinkedList

| Operation | ArrayList | LinkedList |
|------------|------------|------------|
| get() | O(1) | O(n) |
| insert() | O(n) | O(1)* |
| remove() | O(n) | O(1)* |

*After reaching the node.

## Interview Questions

### Q1. Is Java LinkedList singly or doubly linked?
Doubly linked.

### Q2. Why is get() slower in LinkedList?
Because traversal is required.

### Q3. Which is usually preferred in backend development?
ArrayList, unless frequent insertions/removals are needed.

---

# Final Revision Cheatsheet

Hierarchy:

```text
Iterable
   |
Collection
   |
List
   |
ArrayList / LinkedList
```

Most Important Complexities:

```text
ArrayList get()      O(1)
ArrayList add()      O(1) amortized
LinkedList get()     O(n)
LinkedList addFirst() O(1)
```

Most Asked Interview Topics:
- Iterator
- ArrayList Internals
- Size vs Capacity
- ArrayList vs LinkedList
- Synchronization
- Collection vs Collections

# Day 02 - Java Collections Framework Revision
# Topic: HashSet Internals, Hashing, hashCode(), equals(), Object References

> Level: Beginner → Interview Ready
> Goal: Understand how HashSet works internally instead of memorizing APIs.

---

# Topics Covered

1. Hashing
2. Hash Table
3. Buckets
4. Hash Collision
5. hashCode()
6. equals()
7. == vs equals()
8. Object References
9. Why override equals() and hashCode()
10. How HashSet Works Internally

---

# 1. Hashing

## Definition

Hashing is a technique that converts an object into an integer value called a **hash code**.

Java uses this hash code to decide where the object should be stored.

```
Object
   │
   ▼
hashCode()
   │
   ▼
Bucket
```

---

## Why do we need Hashing?

Suppose we have:

```java
ArrayList<Integer> list = new ArrayList<>();

list.add(10);
list.add(20);
list.add(30);
list.add(40);
```

Searching:

```java
list.contains(30);
```

Java checks:

```
10 ❌
20 ❌
30 ✅
```

Time Complexity

```
O(n)
```

Hashing avoids checking every element.

Average Time Complexity

```
O(1)
```

---

## Real Life Example

Library Books

Without sections

```
Search every shelf
```

With sections

```
Go directly to the correct shelf
```

Hashing works similarly.

---

# Interview Questions

### Q1 Why is HashSet faster than ArrayList for searching?

Answer:

HashSet uses hashing to directly locate the bucket instead of checking every element.

---

# 2. Hash Table

A Hash Table is an array consisting of multiple buckets.

Example

```
0
1
2
3
4
5
6
7
```

Each position is called a Bucket.

---

# 3. Buckets

Suppose

```
hashCode(25)=5
```

Java stores

```
Bucket 5

25
```

Similarly

```
hashCode(40)=2
```

```
Bucket 2

40
```

Java searches only inside the required bucket.

---

## Simplified Bucket Formula

```
bucket = hashCode % numberOfBuckets
```

Example

```
2301506 % 16 = 2
```

Actual Java uses bitwise operations internally.

---

# Interview Questions

### What is a Bucket?

A bucket is a storage location inside a hash table where one or more objects are stored.

---

# 4. Hash Collision

Suppose

```
A -> Bucket 2

C -> Bucket 2
```

Different objects

Same bucket

This is called

```
Hash Collision
```

---

## Java Handling

Older Java

```
Linked List
```

Java 8+

```
Red Black Tree (when bucket becomes large)
```

---

## Complexity

Average

```
O(1)
```

Worst Case

```
O(n)
```

---

# Interview Questions

### What is Hash Collision?

When two different objects map to the same bucket.

---

# 5. hashCode()

Every Java object inherits

```java
hashCode()
```

from Object class.

Example

```java
String s = "Java";

System.out.println(s.hashCode());
```

Possible Output

```
2301506
```

Purpose

```
Find Bucket
```

---

## Important Rule

If

```java
a.equals(b)
```

returns

```
true
```

then

```
a.hashCode()==b.hashCode()
```

must also be true.

The reverse is NOT necessary.

Different objects may still have the same hash code.

---

# Interview Questions

### Why is hashCode used?

To determine the bucket in HashSet and HashMap.

---

# 6. equals()

Purpose

Compare object contents.

Example

```java
String s1 = new String("Java");
String s2 = new String("Java");

System.out.println(s1.equals(s2));
```

Output

```
true
```

Because String overrides equals().

---

## Default equals()

Inherited from Object.

Conceptually

```java
public boolean equals(Object obj){
    return this==obj;
}
```

Meaning

```
Reference comparison
```

---

# Interview Questions

### Why does String.equals() return true?

Because String overrides equals() and compares characters.

---

# 7. == vs equals()

## ==

Compares

```
Memory Address (Reference)
```

Example

```java
Student s1 = new Student(1);
Student s2 = new Student(1);

System.out.println(s1==s2);
```

Output

```
false
```

---

## equals()

Compares

```
Object Contents (if overridden)
```

---

## Summary

| == | equals() |
|----|-----------|
| Reference Comparison | Content Comparison |
| Cannot be overridden | Can be overridden |
| Fast | Depends on implementation |

---

# Interview Questions

Difference between == and equals()?

== compares references.

equals() compares logical equality.

---

# 8. Object References

Example

```java
Student s1 = new Student(1);
Student s2 = s1;
```

Memory

```
Object A

↑     ↑

s1   s2
```

Only

```
ONE OBJECT
```

Both variables point to it.

Therefore

```java
s1==s2
```

returns

```
true
```

---

# Important Rule

Whenever you see

```java
Student s2=s1;
```

Immediately think

```
No new object created.
```

---

# Interview Questions

Does

```java
Student s2=s1;
```

create a new object?

Answer

No.

Only a new reference variable.

---

# 9. Why Override equals() and hashCode()

Suppose

```java
class Student{

int id;
String name;

}
```

Now

```java
Student s1=new Student(1,"Suraj");
Student s2=new Student(1,"Suraj");
```

Human says

```
Same Student
```

Java says

```
Different Objects
```

because equals() is not overridden.

HashSet stores both.

---

## Correct Approach

Override

```
equals()

AND

hashCode()
```

Both must always be overridden together.

---

## Why?

HashSet internally performs

```
hashCode()

↓

Find Bucket

↓

equals()
```

If hashCode is different

Objects go to different buckets.

equals() is never called.

Duplicates may get stored.

---

# Interview Questions

### Why override equals()?

To define logical equality.

---

### Why override hashCode()?

To ensure equal objects go into the same bucket.

---

### Can we override only equals()?

No.

---

### Can we override only hashCode()?

No.

---

# 10. Internal Working of HashSet

When

```java
set.add(student);
```

Java performs

```
add(student)
      │
      ▼
hashCode()
      │
      ▼
Find Bucket
      │
      ▼
Bucket Empty?

YES ------------> Store

NO
 │
 ▼
equals()
 │
 ▼
Equal?

YES -----------> Duplicate Not Added

NO ------------> Store
```

---

# Interview Flow

Remember this order

```
hashCode()

↓

Bucket

↓

equals()
```

---

# Important Interview Rules

✔ Equal Objects

Must have same hashCode.

---

✔ Same hashCode

Need not mean equal objects.

(Hash Collision)

---

✔ HashSet uses

1. hashCode()

2. equals()

---

✔ == compares references.

---

✔ equals() compares contents.

---

✔ Student s2=s1;

creates

NO NEW OBJECT.

---

# Common Beginner Mistakes

❌ Thinking == compares values.

Correct

```
Compares references.
```

---

❌ Thinking hashCode compares objects.

Correct

```
It only helps locate the bucket.
```

---

❌ Overriding only equals().

Correct

```
Override equals() and hashCode() together.
```

---

❌ Thinking same hashCode means same object.

Correct

```
Hash Collision is possible.
```

---

# Time Complexity

| Operation | HashSet Average | Worst |
|------------|----------------|--------|
| add() | O(1) | O(n) |
| remove() | O(1) | O(n) |
| contains() | O(1) | O(n) |

---

# Real Backend Applications

- User Login Cache
- Session Management
- Duplicate Email Detection
- Unique Username Storage
- Permission Management
- API Token Storage
- Spring Boot Caching
- HashMap-based Request Processing

---

# Today's Interview Cheat Sheet

✔ Hashing converts an object into a hash code.

✔ Hash code decides the bucket.

✔ Bucket stores objects.

✔ Multiple objects in one bucket = Hash Collision.

✔ hashCode() finds bucket.

✔ equals() checks logical equality.

✔ == compares references.

✔ Override equals() and hashCode() together.

✔ HashSet internally performs

```
hashCode()

↓

Bucket

↓

equals()
```

---

# Today's Learning Summary

✅ Hashing

✅ Buckets

✅ Hash Collision

✅ hashCode()

✅ equals()

✅ == vs equals()

✅ Object References

✅ Overriding equals() and hashCode()

✅ Internal Working of HashSet

---

# Progress Tracker

## Collections Framework

- [x] Collection Interface
- [x] Iterable
- [x] Iterator
- [x] List
- [x] ArrayList
- [x] LinkedList
- [x] Set
- [x] HashSet
- [x] Hashing
- [x] Buckets
- [x] Hash Collision
- [x] hashCode()
- [x] equals()
- [x] == vs equals()
- [x] Object References
- [x] Internal Working of HashSet

Next Topic:

➡️ HashMap Internal Working
➡️ put()
➡️ get()
➡️ Node<K,V>
➡️ Load Factor
➡️ Capacity
➡️ Rehashing
➡️ Java 8 Optimizations
---

# Day 03 - Java Collections Framework Revision
# Topic: HashMap Basics

> Level: Beginner → Interview Ready
> Goal: Understand what HashMap is, how it stores data, and how to use its basic operations.

---

# Topics Covered

1. What is HashMap?
2. Why do we need HashMap?
3. Key-Value Pairs
4. Creating a HashMap
5. put()
6. get()
7. remove()
8. containsKey()
9. containsValue()
10. size()
11. Duplicate Keys vs Duplicate Values
12. Why hashCode() is called before equals()
13. Interview Questions

---

# 1. What is a HashMap?

## Definition

A HashMap is a class in the Java Collections Framework that stores data in the form of **Key-Value pairs**.

Example:

```
Roll No    Student

101   →   Suraj
102   →   Rahul
103   →   Aman
```

Unlike a List, where data is stored by index, a HashMap stores data using a **key**.

---

## Real-Life Examples

### Student Database

```
101 → Suraj
102 → Rahul
103 → Aman
```

### Product Price List

```
Laptop → 70000
Phone  → 30000
Mouse  → 800
```

### Login System

```
Username → Password
```

### JSON Object

```json
{
    "name": "Suraj",
    "age": 19
}
```

Many Java frameworks internally represent this as:

```java
Map<String, Object>
```

---

# 2. Creating a HashMap

```java
HashMap<Integer, String> students = new HashMap<>();
```

Explanation:

```java
HashMap<Integer, String>
```

means

```
Key Type   → Integer

Value Type → String
```

---

# 3. Adding Data

Method

```java
put(key, value)
```

Example

```java
HashMap<Integer, String> students = new HashMap<>();

students.put(101, "Suraj");
students.put(102, "Rahul");
students.put(103, "Aman");
```

Map

```
101 → Suraj

102 → Rahul

103 → Aman
```

Average Time Complexity

```
O(1)
```

---

# 4. Getting Data

Method

```java
get(key)
```

Example

```java
System.out.println(students.get(102));
```

Output

```
Rahul
```

Average Time Complexity

```
O(1)
```

---

# 5. Removing Data

Method

```java
remove(key)
```

Example

```java
students.remove(101);
```

Result

```
102 → Rahul

103 → Aman
```

Average Time Complexity

```
O(1)
```

---

# 6. containsKey()

Checks whether a particular key exists.

Example

```java
students.containsKey(102);
```

Output

```
true
```

---

# 7. containsValue()

Checks whether a value exists.

Example

```java
students.containsValue("Rahul");
```

Output

```
true
```

---

# 8. size()

Returns the number of key-value pairs.

Example

```java
students.size();
```

Output

```
3
```

---

# 9. Duplicate Keys vs Duplicate Values

## Duplicate Keys

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(1, "Spring");
```

Final Map

```
1 → Spring
```

Reason:

The key already exists.

HashMap updates the value instead of creating a new entry.

---

## Duplicate Values

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Java");
```

Result

```
1 → Java

2 → Java
```

This is valid because values can be duplicated.

---

# Rule to Remember

```
Duplicate Keys

❌ Not Allowed

Duplicate Values

✅ Allowed
```

---

# 10. Why hashCode() is called before equals()

Suppose we insert

```java
map.put(101, "Suraj");
```

HashMap performs:

```
put()

↓

hashCode()

↓

Find Bucket

↓

Bucket Empty?

↓

Store
```

---

Suppose another key maps to the same bucket.

Then Java performs

```
hashCode()

↓

Bucket

↓

equals()

↓

Same Key?

↓

Update Value

Else

Store New Entry
```

---

# Complete Flow

```
put(key, value)
       │
       ▼
hashCode()
       │
       ▼
Find Bucket
       │
       ▼
Bucket Empty?
       │
       ├── Yes
       │      │
       │      ▼
       │   Store Entry
       │
       └── No
              │
              ▼
          equals()
              │
      ┌───────┴────────┐
      │                │
      ▼                ▼
 Same Key        Different Key
      │                │
      ▼                ▼
Update Value      Store Entry
```

---

# Why not call equals() first?

Imagine a HashMap containing one million entries.

If Java compared every key using equals(),

Searching becomes

```
O(n)
```

which is slow.

Using hashCode(),

Java directly jumps to the correct bucket.

Average Time Complexity

```
O(1)
```

---

# HashMap Properties

| Property | Value |
|-----------|-------|
| Stores | Key-Value Pairs |
| Duplicate Keys | ❌ No |
| Duplicate Values | ✅ Yes |
| Null Key | ✅ One |
| Null Values | ✅ Multiple |
| Ordered | ❌ No |
| Thread Safe | ❌ No |

---

# Time Complexity

| Operation | Average | Worst |
|------------|---------|--------|
| put() | O(1) | O(n) |
| get() | O(1) | O(n) |
| remove() | O(1) | O(n) |
| containsKey() | O(1) | O(n) |
| containsValue() | O(n) | O(n) |

> Note: `containsValue()` is O(n) because it may need to scan all values.

---

# Interview Questions

### Q1. What does HashMap store?

Answer:

Key-Value pairs.

---

### Q2. Can HashMap have duplicate keys?

Answer:

No.

---

### Q3. Can HashMap have duplicate values?

Answer:

Yes.

---

### Q4. What happens if we insert the same key again?

Answer:

The old value is replaced with the new value.

---

### Q5. Which is called first?

```
hashCode()

or

equals()
```

Answer:

hashCode()

---

### Q6. Why is hashCode() called before equals()?

Answer:

hashCode() quickly finds the correct bucket. equals() is then used only to compare keys within that bucket if necessary.

---

### Q7. Does HashMap maintain insertion order?

Answer:

No.

Use LinkedHashMap if insertion order is required.

---

# Common Beginner Mistakes

❌ Thinking duplicate keys create new entries.

Correct:

Existing value is updated.

---

❌ Thinking duplicate values are not allowed.

Correct:

Duplicate values are allowed.

---

❌ Thinking HashMap searches every key.

Correct:

HashMap uses hashing to jump directly to the correct bucket.

---

# Today's Revision Cheat Sheet

✔ HashMap stores Key-Value pairs.

✔ Keys must be unique.

✔ Values can be duplicated.

✔ put() inserts or updates.

✔ get() retrieves a value using a key.

✔ remove() deletes an entry.

✔ containsKey() checks keys.

✔ containsValue() checks values.

✔ hashCode() is called before equals().

✔ hashCode() finds the bucket.

✔ equals() compares keys only when needed.

---

# Today's Progress

## Collections Framework

- [x] HashMap Introduction
- [x] Key-Value Pairs
- [x] put()
- [x] get()
- [x] remove()
- [x] containsKey()
- [x] containsValue()
- [x] Duplicate Keys
- [x] Duplicate Values
- [x] hashCode() before equals()

Next Topic:

➡️ Internal Working of HashMap
➡️ Node<K,V>
➡️ Bucket Array
➡️ Capacity
➡️ Load Factor
➡️ Rehashing
➡️ Treeification (Java 8)
