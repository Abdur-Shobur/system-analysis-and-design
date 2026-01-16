# Testing & Implementation

---

## 1. Testing

**Definition:**  
Testing is the process of checking software functionality and correctness according to user requirements to improve quality and reliability.

**Key Points:**

- Expensive and time-consuming
- Requires proper planning
- Successful test = finding errors intentionally

**Rules for System Testing:**

- Based on user requirements
- Understand business logic before writing scripts
- Prepare test plan early
- Preferably conducted by a third party
- Conduct on static software
- Test valid and invalid inputs
- Review testing to reduce costs
- Both static and dynamic testing required
- Document test cases and results

---

## 2. Types of Testing

### Testing Principles

1. Testing shows presence of defects
2. Exhaustive testing is impossible
3. Early testing
4. Defect clustering
5. Pesticide paradox
6. Context-dependent testing
7. Absence of errors ≠ correctness

---

### Manual Testing

**Definition:** Testing software manually without automation. Ensures the application meets requirements.

**Types:**

- **White Box Testing**: Developer tests internal code. Focus on flow of inputs/outputs.
- **Black Box Testing**: Test Engineer tests functionality without seeing code.
- **Gray Box Testing**: Combination of white and black box testing.

---

### White Box Testing

- Tests internal structure and coding
- Requires programming skills
- Example: Check how a calculator computes results internally

### Black Box Testing

- Tests only functionality based on requirements
- Code is hidden
- Example: Check if a calculator gives correct output

### Gray Box Testing

- Partial knowledge of internal structure
- Combines functional and code-level testing
- Example: Functional testing with some access to internal code

---

### Types of Black Box Testing

#### Unit Testing

- Test individual programs/modules
- Executes each statement at least once
- Detects maximum errors per module

#### Integration Testing

- Test multiple modules working together
- Finds discrepancies between specifications and implementation
- Checks data consistency, file sizes, indices

#### Functional Testing

- Verifies system works according to specifications
- **Positive Functional Testing:** Valid inputs produce correct outputs
- **Negative Functional Testing:** Invalid inputs handled correctly

---

## 3. Stages of System Testing

1. **Test Strategy**

   - Defines levels, methods, tools, and techniques
   - Example (Blood Bank System): Unit, Integration, System, Acceptance testing; Tools: Selenium, JUnit

2. **Test Plan**

   - Scope, objectives, schedule, resources, responsibilities
   - Example: Donor Registration, Blood Collection, Inventory Update, Blood Request

3. **Test Case Design**

   - Specifies inputs, expected outputs, success criteria
   - Example: Register Donor → Success message & database entry

4. **Test Procedures**

   - Steps to execute test cases and report results
   - Example: Login → Fill form → Save → Verify → Report pass/fail

5. **Test Result Documentation**
   - Summarizes executed, passed, failed test cases and bugs
   - Example: 25 executed, 23 passed, 2 failed (duplicate donor, inventory issue)

---

## 4. Software Quality Assurance (SQA)

**Definition:** Ensures software meets standards and intended performance.

**Objectives:**

- Monitor development and final software
- Ensure compliance with standards and procedures
- Notify teams of SQA activities and results
- Ensure unresolved issues are addressed
- Identify and fix deficiencies

---

## 5. System Maintenance & Review

**Maintenance Prediction (School Management Example):**

1. **Parts most affected by change requests:**

   - Student Info, Timetable, Fee Management, Attendance, Report Cards

2. **Most expensive to maintain:**

   - Integrations, Database tuning, Custom reports

3. **Expected change requests:**

   - Year 1: 15–25
   - Later years: 8–15 annually

4. **Lifetime maintenance cost:**

   - 50–70% of initial development cost
   - Example: $10,000 → $5,000–$7,000 over 10 years

5. **Next-year maintenance cost:**
   - 10–15% of initial cost
   - Example: $10,000 → $1,000–$1,500/year

---
