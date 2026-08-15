## System Analysis And Design

```
F → F → U → D → D → D → T
```

```
System Design & Analysis
├── Feasibility Study
├── Fact Finding
├── Requirement Engineering
├── SDLC Models
├── Use Case Diagram
├── UML Diagrams
├── DFD / HIPO
├── Decision Tree / Table
├── ER Diagram
├── Database Design
├── Normalization
├── Security & Performance
├── Testing
├── Documentation
└── Maintenance

```

### Feasibility Study (সম্ভাব্যতা সমীক্ষা)

**প্রজেক্টটা করা সম্ভব কিনা সেটা যাচাই করা**

- Technical – টেকনোলজি আছে কিনা
- Economic – বাজেট আছে কিনা
- Operational – ইউজার ব্যবহার করতে পারবে কিনা
- Legal – আইনগত সমস্যা আছে কিনা
- Schedule – সময়মতো শেষ করা যাবে কিনা

**উদাহরণ:**
Online Voting System → ইন্টারনেট, সার্ভার, নিরাপত্তা সম্ভব কিনা?

--

### Fact Finding (তথ্য সংগ্রহ)

**সিস্টেম বানানোর আগে তথ্য সংগ্রহ**

- Interview
- Questionnaire
- Observation
- Existing document review

**উদাহরণ:**
ভোটার, নির্বাচন কমিশন, IT টিম থেকে তথ্য নেওয়া

--

### Use Case Diagram

**User আর System-এর interaction দেখায়**

- Actor (User)
- Use Case (কি কাজ করবে)

**উদাহরণ:**
Actor: Voter
Use Case: Login, Vote, View Result

--

### Use Case Relationship

**Use Case এর মধ্যে সম্পর্ক**

- Include – বাধ্যতামূলক
- Extend – ঐচ্ছিক
- Generalization – Parent–Child

**উদাহরণ:**
Vote → include → Login

--

### Pseudocode

**Programming এর আগের লজিক লেখার সহজ ভাষা**

```
START
IF user is valid
  allow vote
ELSE
  show error
END
```

--

### Structured English

**English + programming logic মিশিয়ে লেখা**

**উদাহরণ:**
IF voter is authenticated
THEN allow voting
ELSE deny access

--

### Data Dictionary

**Database এ ব্যবহৃত সব ডাটার বিস্তারিত তালিকা**

| Field    | Type    | Description |
| -------- | ------- | ----------- |
| voter_id | int     | Unique ID   |
| name     | varchar | Voter Name  |

--

### Decision Tree

**Decision নেওয়ার চিত্রভিত্তিক উপায়**

**উদাহরণ:**

```
Is voter valid?
→ Yes → Vote
→ No → Reject

```

--

### Data Flow Diagram (DFD)

**Data কীভাবে system এ flow করে**

**উদাহরণ:**
Level:

- Level 0 (Context)
- Level 1
- Level 2

### HIPO Diagram

**Hierarchy + Input + Process + Output**

--

### Database Design

**Database structure পরিকল্পনা**

- Table
- Primary key
- Foreign key
- Index

--

### ER Model / ER Diagram

**Entity ও তাদের relation**

--

### Normalization

**Database redundancy কমানো**
Forms:

- 1NF
- 2NF
- 3NF (সবচেয়ে বেশি ব্যবহার হয়)

লাভ:

- ডাটা duplication কম
- Consistency বাড়ে

--

### Testing

**System ঠিকমতো কাজ করছে কিনা যাচাই**

- Unit Testing
- Integration Testing
- System Testing
- Acceptance Testing
