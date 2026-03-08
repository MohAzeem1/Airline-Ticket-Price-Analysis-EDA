# Airline Ticket Price Analysis (EDA)

## Project Overview
This project performs **Exploratory Data Analysis (EDA)** on an airline ticket pricing dataset to understand the factors that influence flight ticket prices. The goal is to analyze patterns in ticket prices and identify how variables such as **distance, travel class, booking time, airline, and routes** affect the cost of airline tickets.

The analysis is performed using **Python** and common data analysis libraries including **Pandas, NumPy, Matplotlib, and Seaborn**.

---

## Dataset Description

The dataset contains **250 airline ticket records** with the following features:

| Column | Description |
|------|------|
| Ticket_ID | Unique identifier for each ticket |
| Airline | Airline company operating the flight |
| Origin | Departure city |
| Destination | Arrival city |
| Distance_km | Distance between origin and destination |
| Class | Travel class (Economy, Business, First) |
| Days_Before_Departure | Number of days before departure when the ticket was booked |
| Price_USD | Ticket price in USD |

---

## Tools and Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Exploratory Data Analysis Performed

The following analysis steps were carried out:

1. Data loading and dataset inspection
2. Checking for missing values
3. Checking for duplicate records
4. Statistical summary of the dataset
5. Distribution analysis of ticket prices
6. Airline frequency analysis
7. Airline vs Ticket Price comparison
8. Travel Class vs Ticket Price analysis
9. Distance vs Ticket Price relationship
10. Booking Days vs Ticket Price analysis
11. Correlation heatmap for numerical features
12. Origin vs Ticket Price analysis
13. Destination vs Ticket Price analysis
14. Pairplot visualization for numerical relationships

---

## Key Insights

- Most airline ticket prices fall between **$500 and $3000**, with a few premium tickets costing significantly more.
- **Flight distance has a strong impact on ticket price** — longer flights tend to be more expensive.
- **Booking time affects ticket price** — tickets booked earlier are generally cheaper.
- **Ticket class significantly influences pricing** — First Class tickets are the most expensive, followed by Business and Economy.
- **Different airlines follow different pricing strategies**, resulting in variations in ticket prices.
- Ticket prices also vary depending on **origin and destination cities**, indicating that certain routes are more expensive.

---

## Conclusion

The exploratory data analysis reveals that **distance, travel class, airline, and booking time** are the primary factors affecting airline ticket prices. These insights can be useful for understanding airline pricing patterns and can serve as a foundation for building machine learning models to predict ticket prices.

---

## Repository Structure
