# SQL-Capstone

## 📌 Objective
To analyze airline operations using SQL by exploring bookings, flights, tickets, and delays.  
The goal was to extract meaningful business insights on passenger traffic, revenue, and flight performance.

## 🗂️ Database Schema
The AirlineDB contains multiple interrelated tables:
- *flights* → flight details including aircraft, departure, arrival  
- *boarding_passes* → passenger check-in details  
- *aircrafts* → aircraft model, code, capacity  
- *ticket_flights* → ticket + flight mapping with fares  
- *seats* → seat availability and configuration  
- *bookings* → customer booking info  
- *tickets* → passenger details and ticket data  
- *airports* → airport codes and location  

## 🛠️ SQL Techniques Applied
- *Joins* (INNER, LEFT, RIGHT)  
- *Aggregations* (SUM, COUNT, AVG, GROUP BY)  
- *CTEs* for modular queries  
- *Window Functions* (RANK, DENSE_RANK, ROW_NUMBER, PARTITION BY)  
- *Subqueries* for filtering and KPIs  

## 🔑 Business Questions Answered
- Total number of bookings and revenue generated  
- Most popular flight routes by passenger count  
- Average ticket price by airline and aircraft type  
- Seat occupancy rates and unused capacity  
- Ranking of airports by departures and arrivals  
- Flight delays and cancellation analysis  

## 🧩 Example Query
```sql
-- Rank airports based on number of departing flights
SELECT 
    departure_airport, 
    COUNT(flight_id) AS total_flights,
    RANK() OVER (ORDER BY COUNT(flight_id) DESC) AS airport_rank
FROM flights
GROUP BY departure_airport
ORDER BY total_flights DESC;
