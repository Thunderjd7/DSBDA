# HiveQL Practical 15 – Flight Reservation System

## Aim

Write HiveQL for Flight Reservation System to perform:

1. Creating tables
2. Dropping tables
3. Altering tables
4. Insert values / Load dataset
5. Display data
6. Create index
7. Perform Join operation

---

# Step 1: Start Hadoop Services

```bash
start-dfs.sh
start-yarn.sh
```

---

# Step 2: Open Hive

```bash
hive
```

---

# Step 3: Show Existing Databases

```sql
SHOW DATABASES;
```

---

# Step 4: Create Database

```sql
CREATE DATABASE flights_info;
```

---

# Step 5: Use Database

```sql
USE flights_info;
```

---

# Step 6: Create Flights Table

```sql
CREATE TABLE flights (
    flight_id INT,
    flight_date STRING,
    carrier STRING,
    origin STRING,
    destination STRING,
    dep_delay INT,
    arr_delay INT
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE;
```

---

# Step 7: Display Tables

```sql
SHOW TABLES;
```

---

# Step 8: Insert Values into Flights Table

```sql
INSERT INTO TABLE flights VALUES
(1001, '2008-01-01', 'AA', 'JFK', 'LAX', 10, 5);
```

---

# Step 9: Display Data from Flights Table

```sql
SELECT * FROM flights;
```

---

# Step 10: Load Dataset into Flights Table

```sql
LOAD DATA LOCAL INPATH '/home/pl/Desktop/flights.csv'
INTO TABLE flights;
```

---

# Step 11: Display Data Again

```sql
SELECT * FROM flights;
```

---

# Step 12: Alter Table

```sql
ALTER TABLE flights
ADD COLUMNS (flight_duration INT);
```

---

# Step 13: Describe Table Structure

```sql
DESCRIBE flights;
```

---

# Step 14: Create External Table

```sql
CREATE EXTERNAL TABLE IF NOT EXISTS external_airports (
    airport_code STRING,
    airport_name STRING,
    city STRING,
    state STRING
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE;
```

---

# Step 15: Insert Values into External Table

```sql
INSERT INTO TABLE external_airports VALUES
('CSTM', 'Shivaji Maharaj Airport', 'Mumbai', 'MH');
```

---

# Step 16: Display External Table Data

```sql
SELECT * FROM external_airports;
```

---

# Step 17: Load Dataset into External Table

```sql
LOAD DATA LOCAL INPATH '/home/pl/Desktop/external_airport.txt'
INTO TABLE external_airports;
```

---

# Step 18: Display Data Again

```sql
SELECT * FROM external_airports;
```

---

# Step 19: Perform Join Operation

```sql
SELECT f.flight_id, a.airport_name
FROM flights f
JOIN external_airports a
ON f.origin = a.airport_code;
```

---

# Step 20: Create Index

```sql
CREATE INDEX idx_airport_code
ON TABLE external_airports (airport_code)
AS 'COMPACT'
WITH DEFERRED REBUILD;
```

---

# Step 21: Rebuild Index

```sql
ALTER INDEX idx_airport_code
ON external_airports
REBUILD;
```

---

# Step 22: Drop Table

```sql
DROP TABLE flights;
```

---

# Result

Successfully performed:

* Creating table
* Dropping table
* Altering table
* Inserting values
* Loading dataset
* Displaying data
* Creating index
* Join operation using HiveQL
