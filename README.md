# ⚡ Electricity Billing System

## 1. Introduction
The **Electricity Billing System** is a Java-based desktop application developed using **Java Swing** and **PostgreSQL**.  
The system is designed to automate electricity bill calculation, storage, and bill generation for customers using meter numbers.

This project reduces manual work and provides an efficient way to manage customer and billing information.

---

## 2. Objectives
- To develop a user-friendly electricity billing system
- To store and manage customer details in a database
- To calculate monthly electricity bills automatically
- To generate and display electricity bills
- To understand Java Swing and JDBC connectivity

---

## 3. Technologies Used
- **Programming Language:** Java  
- **User Interface:** Java Swing & AWT  
- **Database:** PostgreSQL  
- **Connectivity:** JDBC  
- **Operating System:** Windows  

---

## 4. System Modules

### 4.1 Login Module
- Provides authentication for system users
- Validates username and password from database

---

### 4.2 New Customer Module
- Adds new electricity consumers
- Stores customer details such as:
  - Name
  - Meter Number
  - Address
  - State & City
  - Email
  - Phone Number

---

### 4.3 Customer Details Module
- Displays all customer records
- Allows printing of customer details

---

### 4.4 Calculate Bill Module
- Selects meter number and month
- Accepts electricity units consumed
- Automatically calculates total bill
- Stores bill data in database

---

### 4.5 Generate Bill Module
- Generates electricity bill for selected customer and month
- Displays:
  - Customer details
  - Meter details
  - Tax details
  - Units consumed
  - Total payable amount

---

### 4.6 Last Bill Module
- Displays previously generated bills
- Shows bill history for a customer

---

### 4.7 Pay Bill Module
- Redirects user to online electricity bill payment website
- Simulates online payment functionality

---

## 5. Database Design

### 5.1 Login Table
```sql
CREATE TABLE login (
    username VARCHAR(50),
    password VARCHAR(50)
);
````

---

### 5.2 Customer Table (emp)

```sql
CREATE TABLE emp (
    name VARCHAR(50),
    meter_number VARCHAR(20) PRIMARY KEY,
    address VARCHAR(100),
    state VARCHAR(30),
    city VARCHAR(30),
    email VARCHAR(50),
    phone VARCHAR(15)
);
```

---

### 5.3 Bill Table

```sql
CREATE TABLE bill (
    meter_number VARCHAR(20),
    month VARCHAR(20),
    units INTEGER,
    amount INTEGER,
    bill_date DATE,
    payment_status VARCHAR(10)
);
```

---

### 5.4 Tax Table

```sql
CREATE TABLE tax (
    meter_location VARCHAR(20),
    meter_type VARCHAR(20),
    phase_code VARCHAR(20),
    bill_type VARCHAR(20),
    days VARCHAR(10),
    meter_rent INTEGER,
    mcb_rent INTEGER,
    service_rent INTEGER,
    gst INTEGER
);
```

---

## 6. Bill Calculation Logic

* Electricity Units × Rate per Unit
* Fixed charges are added:

  * Meter Rent
  * MCB Rent
  * Service Tax
  * GST

**Total Bill = Energy Charge + Fixed Charges**

---

## 7. How to Run the Project

1. Install PostgreSQL
2. Create database `electricity`
3. Create all required tables
4. Update database credentials in `conn.java`
5. Add PostgreSQL JDBC driver to project
6. Run `splash.java`

---

## 8. Advantages of the System

* Easy to use
* Reduces manual errors
* Fast bill calculation
* Secure data storage
* User-friendly interface

---

## 9. Future Enhancements

* Online payment confirmation
* Admin panel for tax updates
* PDF bill generation
* SMS/Email bill notification

---

## 10. Conclusion

The Electricity Billing System successfully demonstrates the use of Java Swing and JDBC for developing a real-world desktop application.
It provides efficient management of electricity billing operations and improves accuracy and reliability.

---

## 11. Developed By

Name: Suraj Chauhan
Course: Electronics & Computer Science Engineering
College: Shree L. R. Tiwari College of Engineering
Location: Mumbai

---

## 12. Declaration

This project is developed as part of academic curriculum and is not intended for commercial use.

```
