# Uber Trips Data Analytics Dashboard 🚖

A comprehensive data analytics dashboard built in Tableau to visualize and analyze Uber trips data. This project explores key metrics such as distance traveled, fare amounts, payment methods, and geographic distribution across major US cities.

## 📸 Dashboard Preview
![Uber Dashboard Preview](Screenshot%202026-03-15%20at%201.22.16%E2%80%AFPM.png)

## 📊 Dataset Overview
The project uses the `uber_trips_dataset_50k.csv` dataset, which contains 50,000 anonymized trips.

**Key Data Points:**
- **Geographic Data:** `pickup_lat`, `pickup_lng`, `drop_lat`, `drop_lng`, `city`
- **Trip Details:** `distance_km`, `fare_amount`, `status` (Completed, Cancelled, No-Show)
- **Time Data:** `pickup_time`, `drop_time`
- **User Demographics:** `rider_id`, `driver_id`, `payment_method` (Cash, Wallet, UPI, Card)

## 🛠 Tools & Technologies
- **Data Visualization & Analytics:** Tableau
- **Data Processing/Format:** CSV

## 🚀 How to Run the Dashboard Locally
1. Ensure you have [Tableau Desktop](https://www.tableau.com/products/desktop) or [Tableau Public](https://public.tableau.com/) installed on your machine.
2. Clone this repository to your local machine:
   ```bash
   git clone https://github.com/yourusername/uber-dashboard.git
   ```
3. Open the `UBER_DASHBOARD.twb` file using Tableau.
4. If prompted to locate the data source, navigate to the `uber_trips_dataset_50k.csv` file within the same folder.

## 💡 Key Insights
* Use the dashboard to explore pickup and drop-off hotspots dynamically.
* Analyze revenue generated across different cities and timeframes.
* Understand user preferences for payment methods and trip statuses.

---
*Created as a Data Analytics portfolio project.*
