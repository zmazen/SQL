# Online Courses Analytics Project

## Overview
This project simulates an **online courses platform** and analyzes user interactions, course enrollments, payments, and reviews.  
We generate **fake users** and manually define courses, then store all data in a **MySQL database**. Python is used to fetch, analyze, and visualize data.

---

## Technologies & Libraries
- **Python Libraries**:
  - `Faker` → Generate fake user data
  - `pandas` → Data manipulation & analysis
  - `plotly.express` → Interactive visualizations
  - `mysql.connector` → Connect Python with MySQL
  - `datetime` → Work with dates
- **Database**: MySQL (tables created in MySQL Workbench)

---

## Database Structure

| Table | Purpose |
|-------|---------|
| `users` | Store user information (name, email, country, signup date) |
| `courses` | Store course information (title, category, price, created_at) |
| `enrollments` | Track which users enrolled in which courses & their progress |
| `payments` | Track payments for courses (amount, date, method) |
| `reviews` | Store course ratings by users |


- **Primary & Foreign Keys:**  
  - Primary keys (`PK`) ensure each record is unique.
  - Foreign keys (`FK`) link tables together, e.g., `user_id` in `payments` links to `users`.
  - Constraints maintain data integrity (you can't add a payment for a non-existent user).


- **Data Insertion:**  
  - Fake data for `users` was generated using Python `Faker`.
  - `courses` data was manually defined.
  - Data inserted via Python with `mysql.connector` (loops over DataFrames and executes SQL inserts).


- **Why Workbench was used:**  
  - Visual interface to check table structures, relationships, and constraints.
  - Easy to test queries and see the database layout before connecting it to Python.


**Note:** The work done here is “behind the scenes” – the final analysis in Python uses SELECT queries to read the data.

---

## Project Steps

### 1. Generate Fake Users
- 100 users generated with `Faker`:
  - Name, Email, Country, Signup Date
- Converted to **Pandas DataFrame**
- Inserted into MySQL `users` table

### 2. Courses Data
- 22 courses manually defined with:
  - Title, Category, Price, Created At
- Converted to DataFrame and inserted into MySQL `courses` table

### 3. Data Analysis
- Load all tables into **Pandas DataFrames** via MySQL connection
- Merge tables for combined analysis
- Analyze:
  1. **Total revenue per course**
  2. **Average rating per course**
  3. **Average completion percentage**
  4. **Payment methods distribution**

---

## Key Insights

### Revenue per Course
- Top earners:
  - `Data Analysis with Pandas` → $130
  - `Python for Beginners` → $125
- Low revenue courses:
  - `Graphic Design Basics` → $45

### Average Ratings
- Perfect scores (5.0):
  - `Digital Marketing 101`, `Machine Learning A-Z`, `Python for Beginners`, `SQL Fundamentals`, `UX/UI Design Fundamentals`
- Lowest rating:
  - `Web Development Bootcamp` → 3.0

### Completion Rates
- Fully completed (100%):
  - `Project Management Essentials`, `Data Visualization with Tableau`
- Low completion (20–30%):
  - `Web Development Bootcamp`, `UX/UI Design Fundamentals`, `SQL Fundamentals`

### Payment Methods
- Most popular: `crypto` (8 payments)
- Others: `paypal` (7), `card` (7)

---

## Visualizations
- **Bar charts**: Revenue, Ratings, Completion %
- **Pie chart**: Payment Methods Distribution
- Interactive charts created with `plotly.express`

---

## How to Run
1. Clone the repository
2. Set up MySQL database `online_courses` and tables
3. Install Python libraries:
   ```bash
   pip install pandas faker mysql-connector-python plotly