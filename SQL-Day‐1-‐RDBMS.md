RDBMS stands for Relational Database Management System. It’s a type of database management system that stores data in tables (rows and columns), and uses relationships between those tables to organize and retrieve data efficiently.
🔑 Key Concepts:
- Table: A collection of related data entries (like a spreadsheet)
- Row (Tuple): A single record in a table
- Column (Attribute): A field that stores specific data about each record
- Primary Key: Uniquely identifies each row in a table
- Foreign Key: Links one table to another
- SQL: The language used to interact with RDBMS


---

### **RDBMS**

* **D = Data**
* **DB = Database**
* **MS = Management System**

**Row** ⇒ **Record**
**Column** ⇒ **Field**

---

**Examples of RDBMS:**

* Oracle
* MS SQL Server
* MySQL
* Sybase
* DB2
* MongoDB *(Note: MongoDB is actually a NoSQL database, not a traditional RDBMS)*
* PostgreSQL
* MS Access

---

**Codd's Rule:**
This likely refers to **E.F. Codd’s 12 rules** defining what constitutes a relational database.

---

**Objects of DB:**

* Table
* View
* Function
* Trigger
* Packages
* Procedure


ACID Properties


ACID is an acronym for the **four key properties** that ensure reliable processing of database transactions in a **Relational Database Management System (RDBMS)**.

---
 A — Atomicity

* A transaction is **all or nothing**.
* Either **all operations** within the transaction are completed, or **none** are.
* If any part of the transaction fails, the entire transaction is rolled back.

**Example:**
Transferring money between bank accounts.
If money is deducted from one account but not added to the other, the transaction fails and both steps are undone.

---

### 🔒 C — **Consistency**

* A transaction must **maintain the integrity** of the database.
* The database must go from one **valid state** to another **valid state**.
* All data must follow **defined rules**, like constraints, triggers, cascades, etc.

**Example:**
If a column is marked as `NOT NULL`, a transaction inserting `NULL` would violate consistency.

---

### 🔁 I — **Isolation**

* Transactions are **independent** and **do not interfere** with each other.
* Intermediate results of a transaction are **invisible** to other transactions until the transaction is committed.

**Example:**
Two users trying to book the last available ticket at the same time — isolation prevents both from booking it.

---

### 💾 D — **Durability**

* Once a transaction is **committed**, it will **remain saved** even in the case of a system failure (power outage, crash, etc.).
* Changes are written to **non-volatile memory**.

**Example:**
If a successful order is placed and the server crashes, the order info is still in the database after recovery.




