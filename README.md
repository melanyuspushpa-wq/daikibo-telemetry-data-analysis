📊 Daikibo Telemetry Data Analysis (Tableau)
🧩 Project Summary

This project analyzes machine telemetry data from four Daikibo manufacturing factories to identify downtime trends and equipment reliability issues. The analysis was conducted in Tableau Desktop, transforming raw IoT data into business insights.

The goal was to determine:

Which factory experienced the highest machine downtime

Which machine types contributed most to failures in that factory

🏭 Factories Included

Meiyo – Tokyo, Japan

Seiko – Osaka, Japan

Berlin – Berlin, Germany

Shenzhen – Shenzhen, China

Each factory operates 9 machine types, sending status updates every 10 minutes.

📂 Dataset Details
Attribute	Description
Format	JSON
Duration	May 2021
Frequency	Every 10 minutes
Key Fields	Factory, Device Type, Timestamp, Status
⚙️ Data Transformation

A calculated field was created in Tableau to measure downtime:

IF [Status] = "Unhealthy" THEN 10
ELSE 0
END


Each Unhealthy signal represents 10 minutes of downtime.

📊 Visualizations Built
1️⃣ Down Time per Factory

Bar chart comparing total downtime across all locations.

2️⃣ Down Time per Device Type

Bar chart showing downtime by machine type.

3️⃣ Interactive Dashboard

Combines both charts

Selecting a factory filters machine performance data dynamically

🔍 Key Insights

Identified the factory with the highest operational downtime

Pinpointed machine types with frequent failures

Enabled interactive analysis for operational decision-making

🛠 Tools & Skills Used

Tableau Desktop

Data Visualization

Calculated Fields

Dashboard Design

JSON Data Handling

Business Data Analysis

💼 What This Project Demonstrates

✔ Converting IoT telemetry into actionable metrics
✔ Building interactive dashboards for business users
✔ Applying data visualization for operational analysis
✔ Translating raw data into decision-support insights

This project was completed as part of a data analytics simulation inspired by real-world industry scenarios, focusing on operational efficiency and equipment monitoring.