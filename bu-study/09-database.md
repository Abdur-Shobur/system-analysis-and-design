# Normalization & E-R Diagram

---

## 1. Normalization

**Normalization** is a database design technique that:

- Reduces data redundancy
- Eliminates anomalies like insertion, update, and deletion anomalies
- Divides larger tables into smaller, related tables using relationships

**Purpose:**

- Store data logically
- Avoid repetitive data

---

## 2. Basic Types of Normal Forms

### First Normal Form (1NF)

- Eliminate repeating groups in a table
- Create separate tables for related data
- Identify primary key for each table

### Second Normal Form (2NF)

- Remove redundant data
- Create separate tables for values that apply to multiple records
- Use foreign keys to relate tables

### Third Normal Form (3NF)

- Remove fields not dependent on primary key

### Other Forms

- Fourth Normal Form (4NF)
- Boyce-Codd Normal Form (BCNF)
- Fifth Normal Form (5NF)
  > Rarely used in practical design, may affect efficiency but not functionality

---

## 3. Example of Normalization

### Step 1: Unnormalized Table

| Student# | Name | Class1 | Class2 | Class3 | Advisor | Adv-Room | Age | Phone |

### Step 2: First Normal Form (1NF)

- Separate table for classes
- Eliminate repeating groups

### Step 3: Second Normal Form (2NF)

- Remove redundant data
- Split tables into **Students** and **Classes**
- Link with foreign key

### Step 4: Third Normal Form (3NF)

- Remove data not dependent on primary key
- Move Adv-Room from Students to Faculty table

---

## 4. ER Model / Diagram

**Entity-Relationship (ER) Model**:

- Represents entities and relationships in a database
- Provides logical structure graphically

**Purpose of ER Diagram:**

- Easy conversion into database tables
- Visualizes real-world objects and relationships
- No technical knowledge needed
- Standard way to represent data

---

## 5. Symbols in ER Diagram

| Symbol           | Meaning                          |
| ---------------- | -------------------------------- |
| Rectangle        | Entity                           |
| Ellipse          | Attribute                        |
| Diamond          | Relationship                     |
| Line             | Connects attributes and entities |
| Double Ellipse   | Multi-valued Attribute           |
| Double Rectangle | Weak Entity                      |

---

## 6. Components of ER Diagram

### Entities

- **Strong Entity:** Has primary key, independent of others
- **Weak Entity:** Cannot exist without a strong entity

### Attributes

- **Key Attribute:** Uniquely identifies entity
- **Composite Attribute:** Made of multiple attributes (e.g., Address → Street, City, State)
- **Multivalued Attribute:** Can have multiple values (e.g., Phone)
- **Derived Attribute:** Can be calculated from other attributes (e.g., Age from DOB)

### Relationships

- **One-to-One (1:1):** Each entity maps to exactly one entity
- **One-to-Many (1:N):** One entity maps to multiple entities
- **Many-to-One (N:1):** Many entities map to one entity
- **Many-to-Many (N:M):** Many entities map to many entities

---

## 7. ER Diagram Example (University Database)

- Entities: Student, Teacher, Course
- Relationships: Enrolled in, Assigned to, Manages, etc.

---

## 8. Class Activity Scenario

**Actors:** Teacher, Student, Head, Admin

**Rules:**

- Students are assigned to teachers
- Teachers have personal rooms
- Head meets with teachers
- Admin monitors activities and pays salary

**Student Attributes:**

- ID, Name, Age, Phone, Address (road, sector, house)

**Teacher Attributes:**

- ID, Name, Phone, Room No, Blood Group, Address

**Sample Table Data:**

| Name | ID  | Type    | Room | Result | Address | Phone | Group | Age | Salary |
| ---- | --- | ------- | ---- | ------ | ------- | ----- | ----- | --- | ------ |
| A    | 4   | Student | 80   | Dhaka  | 017-11  |       |       |     |        |
| B    | 4   | Teacher | A2   | Natore | 016     | A+    | 5000  |     |        |
| C    | 3   | Student | 70   | India  | 018-12  |       |       |     |        |
| D    | 2   | Student | 75   | Shavar | 019-14  |       |       |     |        |
