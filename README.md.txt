# Airbnb Data Pipeline (Airflow + Python + PostgreSQL)

This project automates a complete ETL pipeline using Apache Airflow.  
It extracts Airbnb listings data from a CSV file, cleans and transforms the data using Python,  
and loads it into a PostgreSQL database for analysis.

This project is designed for Data Engineering portfolios and can be deployed locally.

---

## 🏗 Project Architecture

1. Airflow triggers the DAG daily
2. Python extracts data from CSV
3. Transformations applied using Pandas
4. Data loaded into PostgreSQL
5. Airflow monitors and manages the workflow

---

## 📐 Architecture Diagram

                +-------------+
                |   Airflow   |
                +------|------+
                       |
                       v
         +-----------------------------+
         |    Extract Airbnb CSV       |
         +-------------|---------------+
                       |
                       v
         +-----------------------------+
         |   Transform (Python/Pandas) |
         +-------------|---------------+
                       |
                       v
         +-----------------------------+
         |     Load to PostgreSQL      |
         +-----------------------------+

---

## 🚀 Tech Stack

- **Apache Airflow** — Workflow orchestration  
- **Python (Pandas)** — Data cleaning & transformations  
- **PostgreSQL** — Storage layer  
- **SQL** — Table creation and updates  

---

## 🗄 Database Schema

The PostgreSQL table (`airbnb_listings`) contains:

| Column            | Type    |
|-------------------|---------|
| id                | INT (Primary Key) |
| name              | TEXT    |
| host_id           | INT     |
| city              | TEXT    |
| price             | FLOAT   |
| minimum_nights    | INT     |
| availability_365  | INT     |

---

## 📦 Folder Structure

airbnb-data-pipeline/
│
├── dags/
│ └── airbnb_etl.py
│
├── sql/
│ └── create_table.sql
│
├── data/
│ └── sample_listings.csv
│
├── README.md
│
└── requirements.txt

---

## ▶️ How to Run the Project

### 1️⃣ Install Dependencies

pip install -r requirements.txt


### 2️⃣ Start Airflow

airflow standalone


(Wait for Airflow UI to start at: http://localhost:8080)

---

### 3️⃣ Configure PostgreSQL Connection in Airflow

Go to:

> Airflow UI → Admin → Connections → Add

Enter:

- **Conn ID:** `postgres_airbnb`  
- **Conn Type:** Postgres  
- **Host:** localhost  
- **Database:** airbnb  
- **User:** postgres  
- **Password:** yourpassword  
- **Port:** 5432  

Save it.

---

### 4️⃣ Create Database Table

Run SQL script:

psql -U postgres -d airbnb -f sql/create_table.sql


---

### 5️⃣ Trigger the DAG

In Airflow UI:

- Find DAG: **airbnb_etl**
- Turn toggle ON
- Click **Trigger DAG**

The pipeline will extract, clean, and load data automatically.

---

## 📊 Sample Dataset

A small CSV file is included in `/data/sample_listings.csv`:
id,name,host_id,city,price,minimum_nights,availability_365
101,Sunny Apartment,447,New York,120,2,180
102,Cozy Studio,890,Los Angeles,90,1,200
103,Beach House,321,Miami,200,3,150
104,Modern Loft,888,Chicago,110,2,220


---

## 💡 Future Enhancements

- Load raw data into AWS S3  
- Use real Airbnb API instead of static CSV  
- Add dbt for data modeling  
- Add dashboards using Power BI or Tableau  

---

## 📌 Purpose of This Project

This project demonstrates:

- ETL design
- Airflow DAG creation
- Python data transformation
- SQL table design
- Data engineering best practices

Useful for job applications, portfolios, and GitHub showcase.

---

## 📞 Contact / Credits

Created as part of a Data Engineering learning portfolio.  
Feel free to modify and extend as needed.

