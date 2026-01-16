## STRUCTURED ANALYSIS & USE CASE MODEL APPLICATIONS

---

## 1. Structured Analysis

**Structured Analysis** is a systematic development method that helps analysts understand and design a system in a logical way.

### Definition

Structured Analysis uses graphical tools to:

- Analyze an existing system
- Understand system activities clearly
- Develop a new system specification that is easy for users to understand

---

### Characteristics of Structured Analysis

- Uses **graphical representation**
- Divides processes into smaller parts
- Focuses on **logical design**, not hardware or vendor
- Works from **high-level overview** to **low-level details**
- Easy for both users and developers to understand

---

## 2. Structured Analysis Tools

The main tools used in structured analysis are:

- Data Flow Diagrams (DFD)
- Data Dictionary
- Decision Trees
- Decision Tables
- Structured English
- Pseudocode

---

## 3. Data Flow Diagram (DFD)

A **Data Flow Diagram (DFD)** is a graphical representation of how data flows within an information system.

### Key Points

- Shows incoming data, outgoing data, and stored data
- Does not show program logic or control flow
- Focuses only on **data movement**

---

### DFD vs Flowchart

| DFD                 | Flowchart             |
| ------------------- | --------------------- |
| Shows data flow     | Shows control flow    |
| No decision symbols | Uses decision symbols |
| Logical view        | Program-oriented      |

---

### Types of DFD

1. **Logical DFD**

   - Focuses on business processes
   - Shows what the system does

2. **Physical DFD**
   - Shows how the system is implemented
   - Includes hardware, software, and people

---

### Components of DFD

1. **Entity**

   - Source or destination of data
   - Represented by a rectangle

2. **Process**

   - Activity performed on data
   - Represented by a circle or rounded rectangle

3. **Data Store**

   - Stores data
   - Represented by an open rectangle

4. **Data Flow**
   - Movement of data
   - Represented by arrows

---

## 4. Decision Tree

A **Decision Tree** shows conditions and actions in a tree-like structure.

### Features

- Used for complex decision-making
- Shows the sequence of decisions
- Easy to understand visually

### Symbols

- Circle → Condition
- Square → Action

### Limitation

- Cannot represent all combinations of conditions clearly

---

## 5. Decision Table

A **Decision Table** represents complex decision logic in a tabular format.

### When to Use

- When actions depend on multiple conditions

---

### Components of a Decision Table

1. **Condition Stub** – List of conditions
2. **Action Stub** – List of actions
3. **Condition Entry** – Y / N values
4. **Action Entry** – X indicates action performed

---

### Steps to Create a Decision Table

1. Identify all conditions
2. Identify all possible actions
3. Create all possible rules
4. Assign actions to each rule
5. Verify with end users

---

### Symbols Used in Decision Tables

- **Y** – Condition satisfied
- **N** – Condition not satisfied
- **X** – Action performed
- **Blank** – Action ignored

---

## 6. Data Dictionary

A **Data Dictionary** stores metadata (data about data).

### Purpose

- Defines database structure
- Improves data consistency
- Used mainly by database administrators

### Information Stored

- Table names and schemas
- Field names and data types
- Primary and foreign keys
- Security and access rules
- Physical storage details

---

## 7. Structured English

**Structured English** describes system logic using simple English statements.

### Features

- Based on structured programming concepts
- Uses IF, ELSE, WHILE, DO
- No strict syntax rules
- Easy for non-programmers to understand

### Best Used When

- There are sequences, loops, and decisions

---

## 8. Pseudocode

**Pseudocode** describes program logic in plain English.

### Features

- Not a real programming language
- Focuses on logic, not syntax
- Replaces flowcharts
- Improves readability

### Example

```
IF number is even
PRINT "Even"
ELSE
PRINT "Odd"
```

---

## 9. Use Case Diagram (UML)

A **Use Case Diagram** shows how users interact with a system.

### Purpose

- Understand system functionality
- Communicate with stakeholders
- Define system requirements

---

### Use Case Diagram Components

1. **Actor**

   - External user or system
   - Represented by a stick figure

2. **Use Case**

   - System function
   - Represented by an oval

3. **System Boundary**
   - Defines system scope
   - Represented by a rectangle

---

## 10. Use Case Relationships

### Association

- Simple interaction between actor and use case

### Include

- One use case always includes another
- Encourages reuse

### Extend

- Optional behavior
- Occurs only under specific conditions

### Generalization

- “Is-a” relationship
- Specialized use cases

---

## 11. Steps to Draw a Use Case Diagram

1. Identify actors
2. Identify use cases
3. Connect actors and use cases
4. Draw system boundary
5. Define relationships
6. Review and refine
7. Validate with stakeholders

---

## 12. Class Activity – UML Diagram (Text Description)

### Actors

- Student
- Teacher
- Admin

### Common Use Cases (Student & Teacher)

- Registration
- Login
- View Profile

### Teacher Additional Use Cases

- Enter Result
- Take Salary
  - Salary Method:
    - Cash
    - Card

### Admin Use Cases

- Login
- Update Information
- Add Teacher
- Delete Teacher

**Note:**

- “Take Salary” is generalized into **Cash** and **Card**
- Admin manages system data and users

---

## Conclusion

- Structured Analysis simplifies system understanding
- DFD explains data flow clearly
- Decision Trees and Tables handle complex logic
- UML Use Case diagrams show user-system interaction
- These tools help build efficient and user-friendly systems

---
