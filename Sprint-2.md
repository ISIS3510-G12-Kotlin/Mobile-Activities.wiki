# Business Questions Implemented

## Type 2 – Direct User Experience Improvement
- What are the most consulted university events within the application? 

Rationale:
By tracking which events are most frequently viewed, we can improve content personalization and recommendations. This data can help university departments optimize event promotion and scheduling, ensuring higher attendance and relevance. It also supports better user engagement by surfacing trending or popular activities directly on the app's home screen.

- Which campus locations are searched for most frequently in the navigation feature?

Rationale:
Identifying the most searched locations enables the app to offer faster shortcuts or suggest those destinations upfront. It also helps inform the university of which buildings may require better signage or support services. Moreover, heatmaps of popular locations can help improve campus planning and accessibility.


## Type 3 – Features Analysis
- Which campus zones exhibit the highest engagement with specific application features (e.g., navigation, event calendar), and how do usage patterns differ across these zones?

Rationale:
Understanding where students use certain features most helps tailor the app experience based on location (e.g., show event notifications near auditoriums or offer real-time directions around the parking lot). It also supports infrastructure decisions, such as where to place information screens, QR codes, or app usage prompts. Furthermore, recognizing differences in usage across zones can inform feature updates or enhancements aligned with real-life behavior patterns.

# **Analytics Pipeline (AP)**  

This pipeline extracts, processes, and analyzes user location data recorded by the application's GPS. The data is transformed for analysis and subsequent visualization in a dashboard.  

## **1. Data Extraction (`LocationDataCollector.kt`)**  
The application collects user location data throughout the day using GPS sensors. This information includes:  

- Latitude and longitude.  
- Timestamp.  
- User identifier.  

The data is temporarily stored in the device's memory before being processed.  

## **2. Data Transformation (`DataProcessor.kt`)**  
Once extracted, the data undergoes a transformation process:  

- Erroneous or incomplete location data is removed.  
- Trajectories and distances traveled are calculated.  
- Data is grouped by user and time periods.  

This process structures the data for analysis.  

## **3. Data Loading (`DataExporter.kt`)**  
After processing, the data is stored in CSV files or sent to a centralized database. This step ensures that the data can be used for reports or visualizations.  

## **4. Data Visualization (`AnalyticsDashboard.kt`)**  
Finally, the transformed data is presented in a visual dashboard with metrics such as:  

- Movement heat maps.  
- Most frequently traveled routes.  
- Average time spent in specific locations.  

This provides an interactive interface for location data analysis.  

## Diagram of the Pipeline

![image](https://github.com/user-attachments/assets/36a4ee3c-56b6-4ba2-8489-75409533e5b9)

# Archq Di

# List of Implemented Features
- User Authentication
- Brightness adjustment depending on environment 
- Navigation map for users