# 🚖 Ola Ride Bookings Dashboard (Bengaluru)

An interactive **Power BI dashboard** that analyses 100,000 Ola ride bookings in Bengaluru for October 2026. It covers booking outcomes, vehicle-type performance, revenue and payment trends, cancellation behaviour, and driver/customer ratings across five report pages.

![Ola Dashboard – Overall page](Ola_Dasboard.png)

---

## 📌 Project Overview

Ride-hailing platforms lose revenue every time a booking fails. This project turns raw booking data into a dashboard that helps answer questions like:

- How many bookings succeed, and why do the rest fail?
- Which vehicle types generate the most bookings and revenue?
- Who cancels more, drivers or customers, and for what reasons?
- Which payment methods do customers prefer?
- How do driver and customer ratings vary across vehicle types?

## 📊 Key Insights (Oct 1 – Oct 31, 2026)

| Metric | Value |
|---|---|
| Total bookings | **100,000** |
| Successful bookings | **62,000 (62%)** |
| Cancelled by driver | 18,000 (18%) |
| Cancelled by customer | 10,000 (10%) |
| Driver not found | 10,000 (10%) |
| Total booking value | **₹15.67M** |
| Avg. booking value | ₹252.76 |
| Avg. ride distance | 10.08 km |
| Avg. driver rating | 4.34 |
| Avg. customer rating | 4.39 |

**Highlights**

- Only **62%** of bookings are completed, and driver cancellations (18%) outnumber customer cancellations (10%).
- **Auto** is the most-booked vehicle type (22,055 bookings), followed by Mini and Prime Sedan.
- **Prime Sedan** (₹3.16M) and **Prime Plus** (₹3.02M) lead in booking value, and **Prime SUV** has the highest average fare (~₹457).
- **UPI** is the most-used payment method for successful rides (~45%), followed by Cash (~30%).
- Top customer cancellation reason: *"Driver is not moving towards pickup location"*.
- Top driver cancellation reason: *"Personal & Car related issues"*.

## 🗂️ Dashboard Pages

| Page | What it shows |
|---|---|
| **Overall** | Total bookings, total booking value, booking status donut chart, ride volume over time, date slicer |
| **Vehicle Type** | Bookings, revenue, distance and performance KPIs for each vehicle type |
| **Revenue** | Revenue by vehicle type, payment method breakdown, customer-wise revenue table |
| **Cancellation** | Cancellation rate, driver cancellation reasons, customer cancellation reasons |
| **Ratings** | Driver and customer rating KPIs across vehicle types |

All pages share a **date slicer** and a left-hand navigation panel built with action buttons.

## 📁 Repository Structure

```
Ola-Dashboard/
├── ola-dashboard.pbit            # Power BI template file (report + data model, no data cached)
├── Bengaluru_Ride_Bookings.xlsx  # Source dataset (100,000 rows)
├── Ola_Dasboard.png              # Dashboard screenshot
└── README.md
```

## 🗃️ Dataset

`Bengaluru_Ride_Bookings.xlsx` contains three sheets:

| Sheet | Description |
|---|---|
| `Bengaluru Rides Data` | Main dataset: 100,000 bookings × 20 columns |
| `Summary Dashboard` | Pre-computed KPIs and payment method breakdown |
| `Sheet1` | Average distance and rating per vehicle type |

**Main columns:** `Date`, `Time`, `Booking ID`, `Booking Status`, `Customer ID`, `Vehicle Type`, `Pickup Location`, `Drop Location`, `Avg VTAT`, `Avg CTAT`, `Cancelled Rides by Customer`, `Reason for cancelling by Customer`, `Cancelled Rides by Driver`, `Incomplete Rides`, `Incomplete Rides Reason`, `Booking Value`, `Ride Distance`, `Driver Ratings`, `Customer Rating`, `Payment_Method`

- **Vehicle types:** Auto, Bike, eBike, Mini, Prime Sedan, Prime Plus, Prime SUV
- **Booking statuses:** Success, Canceled by Driver, Canceled by Customer, Driver Not Found
- **Payment methods:** UPI, Cash, Credit Card, Debit Card, Ola Money
- **Coverage:** 50 pickup locations across Bengaluru

## 🧮 DAX Measures

```DAX
Cancel_percentage =
DIVIDE(
    COUNTROWS(
        FILTER(
            'Bengaluru Rides Data',
            CONTAINSSTRING('Bengaluru Rides Data'[Booking Status], "cancel")
        )
    ),
    COUNTROWS('Bengaluru Rides Data'),
    0
)
```

## 🚀 How to Use

1. **Clone** the repository:
   ```bash
   git clone https://github.com/shadow190202/Ola-Dashboard.git
   ```
2. Install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (Windows).
3. Open `ola-dashboard.pbit`. Power BI will prompt you for the data source.
4. Point it to the local `Bengaluru_Ride_Bookings.xlsx` file. The template was built with an absolute path on the author's machine, so you may need to change the source via **Transform data → Data source settings → Change Source**.
5. Click **Load** and explore the dashboard.

## 🛠️ Tools & Skills Used

- **Power BI Desktop**: data modelling, visuals, navigation, slicers
- **Power Query**: loading and shaping data from Excel
- **DAX**: calculated measures
- **Microsoft Excel**: source data and summary sheet

## 🔮 Future Improvements

- Add pickup/drop location maps and a peak-hours (time-of-day) analysis
- Add drill-through pages for individual customers and routes
- Publish to Power BI Service with scheduled refresh
- Add forecasting for ride volume

## 👤 Author

**Shreyansh Sahu**
GitHub: [@shadow190202](https://github.com/shadow190202)

---

⭐ If you found this project useful, consider giving the repo a star!
