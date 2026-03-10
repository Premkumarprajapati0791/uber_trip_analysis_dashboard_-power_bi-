# Uber Trip Analysis – Detailed Project Report

## 1. Project Overview

The Uber Trip Analysis project is designed to analyze trip booking patterns using Power BI. The objective of this project is to build an interactive business intelligence dashboard that helps analyze customer booking behavior, trip demand patterns, and operational performance.

The dataset used in this project contains more than **100,000 trip records**, enabling realistic data analysis similar to real-world business scenarios.

The dashboard helps answer important business questions such as:

* When do most bookings occur?
* Which vehicle type is most popular?
* Which locations generate the most trips?
* What payment methods are commonly used?

---

# 2. Dataset Description

The dataset used in this project contains detailed Uber trip records.

### Main Columns

* **Trip ID** – Unique identifier for each trip
* **Pickup Date** – Date of the trip
* **Pickup Hour** – Hour when the trip started
* **Vehicle Type** – Type of Uber vehicle (UberX, Uber Green, Uber Comfort, Uber Black)
* **Payment Type** – Method used to pay for the trip
* **Passenger Count** – Number of passengers in the trip
* **Trip Distance** – Distance traveled during the trip
* **Booking Value** – Cost of the trip
* **Pickup Location ID** – Pickup location identifier
* **Drop-off Location ID** – Drop-off location identifier

The dataset includes **100K+ records**, making it suitable for performance and trend analysis.

---

# 3. Data Modeling

A **Star Schema data model** was implemented to improve performance and maintain a clean structure.

![Details](screenshot/Data%20Model.png)

### Fact Table

**Trip Details**

This table contains all transactional trip data such as:

* Trip ID
* Pickup Date
* Vehicle Type
* Payment Type
* Passenger Count
* Trip Distance
* Booking Value
* Pickup Location ID
* Drop-off Location ID

### Dimension Table

**Location Table**

This table contains location information used to describe pickup and drop-off points.

Columns include:

* LocationID
* Location Name
* Zone
* City/Borough

---

# 4. Relationships

Two relationships were created between the tables.

### Active Relationship

Trip Details[PULocationID] → Location Table[LocationID]

This relationship is used to analyze **pickup locations**.

### Inactive Relationship

Trip Details[DOLocationID] → Location Table[LocationID]

This relationship is used for **drop-off location analysis**.

Since Power BI allows only one active relationship between two tables, the second relationship was set as inactive and activated using DAX.

Example:

```
USERELATIONSHIP(
'Trip Details'[DOLocationID],
'Location Table'[LocationID]
)
```

---

# 5. Key Performance Indicators (KPIs)

The dashboard tracks the following important metrics:

* **Total Bookings:** 103.7K
* **Total Booking Value:** $1.6M
* **Average Booking Value:** $14.98
* **Total Trip Distance:** 349K miles
* **Average Trip Distance:** 3 miles
* **Average Trip Time:** 16 minutes

These KPIs help measure operational performance and customer demand.

---

# 6. Dashboard Design

The dashboard consists of **three analytical pages**.

![Overview](screenshot/Overview.png)

![Time Analysis](screenshot/Time_analysis.png)

![Details](screenshot/Details.png)

---

## 6.1 Overview Analysis

This page provides a high-level view of business performance.

Key visuals include:

* **Total Bookings:** 103.7K
* **Total Booking Value:** $1.6M
* **Average Booking Value:** $14.98
* **Payment Type Distribution:** Uber Pay contributes **70.74%** of the total booking value
* **Trip Time Category Analysis:** Peak booking time is between **10:10 AM and 7:10 PM**
* **Vehicle Type Performance:** **UberX** leads in total bookings, total booking value, and total trip distance
* **Most Frequent Pickup Location:** Penn Station / Madison Square West
* **Most Frequent Drop-off Location:** Upper East Side North
* **Longest Trip:** Lower East Side → Crown Heights North (**144.1 miles**)

This page helps stakeholders quickly understand overall performance.

---

## 6.2 Time Analysis

This page focuses on booking trends across time.

Visualizations include:

* Bookings by Pickup Time
* Bookings by Day of Week
* Hour vs Day Demand Heatmap

Insights from this page help identify:

* **Peak demand hours:** 9:10 AM to 7:10 PM
* **Low demand periods:** 1:30 AM to 5:30 AM
* **Weekend trend:** Booking activity increases from **Friday to Saturday**

---

## 6.3 Detailed Data Analysis

This page displays detailed trip-level information.

Columns include:

* Trip ID
* Pickup Date
* Pickup Hour
* Vehicle Type
* Payment Type
* Passenger Count
* Trip Distance
* Booking Value
* Location

This view allows users to drill down into individual trip records.

---

# 7. Key Business Insights

The analysis revealed several important insights:

* **UberX** is the most frequently used vehicle type.
* Certain pickup locations generate significantly higher demand.
* Afternoon and evening hours experience peak trip activity.
* Digital payment methods dominate over cash payments.
* Weekend bookings tend to increase compared to weekdays.

These insights can help improve operational planning and demand forecasting.

---

# 8. Tools and Technologies Used

* **Power BI** – Data visualization and dashboard creation
* **DAX (Data Analysis Expressions)** – Data calculations and advanced metrics
* **Data Modeling** – Star schema design
* **CSV Dataset** – Data source for analysis

---

# 9. Conclusion

The Uber Trip Analysis dashboard provides an interactive platform for exploring trip data and identifying patterns in customer behavior and booking demand.

The project demonstrates practical skills in:

* Data modeling
* Advanced DAX calculations
* Dashboard design
* Business data analysis

This project simulates a real-world analytics environment where data is used to support **data-driven business decisions**.
