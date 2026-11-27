# Car Rental Operations Dashboard (Power BI)

An interactive Power BI dashboard built to analyze car rental operations, contract distribution across branches, rental value by vehicle category, and booking status performance.

## Dashboard Overview
![Dashboard Overview](IMG_4247.jpeg)

## Interactive Filtering (`Branch = جدة`)
Filtering by the **Jeddah** branch dynamically updates the KPI cards (`3` contracts and `3K` rental value) along with the booking status and car type visuals.
![Filtered by Jeddah](IMG_4248.jpeg)

## Dataset & DAX Measures
The report is built on a structured dataset of **15 rental records** across **6 fields** (`رقم العقد`, `الفرع`, `نوع السيارة`, `حالة الحجز`, `عدد الأيام`, `قيمة الإيجار`), using two DAX measures:

![Total Contracts DAX](IMG_4249.jpeg)
![Total Rental Value DAX](IMG_4250.jpeg)

## Key Visuals & Controls
* **KPI Cards:** `Total Rental Value` (`15K`) and `Total Contracts` (`15`).
* **Booking Status Distribution (Pie Chart):** Breaks down bookings across `مكتمل`, `قيد التنفيذ`, and `ملغي`.
* **Rental Value by Car Type (Bar Chart):** Compares rental revenue across `SUV`, `سيدان`, and `بيك أب`.
* **Contracts by Branch (Column Chart):** Displays contract volume across branches.
* **Slicers:** Interactive filtering by `Branch` and `Car`.
