# About Safe_DrivingBuddy
Safe Driving Buddy is a Python-based data analysis and visualization project that helps users explore traffic crash patterns in Iowa using Fatality Analysis Reporting System (FARS) data. The project combines crash datasets, analyzes trends, and creates interactive maps and visualizations that highlight high-risk locations, roadway conditions, weather factors, and other characteristics associated with fatal crashes. By visualizing crash data, the project supports greater awareness of traffic safety risks and encourages informed travel decisions.

## Iowa Crash Analysis 
This project analyzes crash data from the National Highway Traffic Safety Administration (NHTSA) Fatality Analysis Reporting System (FARS). The notebook loads crash records, combines multiple years of data, and generates visualizations and maps to identify crash patterns, geographic hotspots, and temporal trends across Iowa.

## Running the Notebook with the Default Dataset
This project includes a pre-combined Iowa crash dataset covering years 2014–2024.

The default dataset is:

data/iowa_fars_2014_2024.json

### Step 1: Verify the Data File
Before running the notebook, confirm that the following file exists in the data folder:

data/iowa_fars_2014_2024.json
This file contains the combined Iowa crash data used for analysis and visualization.

### Step 2: Install Required Dependencies
Open a terminal in the project directory and install the required Python packages:

pip install -r requirements.txt

### Step 3: Launch Jupyter Notebook
From the project directory, start Jupyter Notebook:

jupyter notebook

### Step 4: Open the Notebook
Open the notebook:

iowa_crash_map.ipynb

### Step 5: Run the Notebook
Select:

Kernel → Restart & Run All
or execute the notebook cells one at a time from top to bottom.

### Step 6: Review the Results
The notebook loads data from:

data/iowa_fars_2014_2024.json
and generates maps, crash visualizations, and summary statistics.


## Downloading FARS Data
The script download_fars_crashes.py downloads crash data directly from the National Highway Traffic Safety Administration (NHTSA) Fatality Analysis Reporting System (FARS).

The years and state are specified in the main() function.

Current settings:

first_year = 2014
last_year = 2024
state_fips = 19
The FIPS code 19 represents Iowa.

### Downloading a Different Year Range
Example:

first_year = 2020
last_year = 2022
This downloads crash data for:

2020
2021
2022
Downloading a Different State
Modify:

state_fips = 19
Common examples:

State	FIPS Code
Iowa	19
Minnesota	27
California	06
Texas	48

### Run the Download Script
python download_fars_crashes.py
The script creates one JSON file for each selected year.

Example:

Iowa_crashes/

iowa_fars_2020.json,
iowa_fars_2021.json,
iowa_fars_2022.json,

## Combining Multiple Years
When more than one year is downloaded, the yearly JSON files can be combined into a single dataset.

### Step 1: Download Multiple Years
Example:

Iowa_crashes/

iowa_fars_2020.json,
iowa_fars_2021.json,
iowa_fars_2022.json,
iowa_fars_2023.json,
iowa_fars_2024.json,

### Step 2: Place Files in a Single Folder
Store all yearly JSON files in the same directory.

### Step 3: Run the Combine Script
python combine_yearly_data.py
Step 4: Generated Output
The combine script creates a single JSON dataset.

Example:

data/iowa_fars_2014_2024.json

### Common Variables
The combine process keeps only variables shared across all selected years. For this project, we assume the common variables are the same variables used throughout the notebook analysis.

## Visualizations and Findings
### Intersection Crash Map
![Intersection Crash Map.png](images/image-1.png)

Technique: 
This visualization uses an interactive Folium map to display fatal crash locations across Iowa. Each crash is plotted using latitude and longitude coordinates from the FARS dataset. Marker colors represent the type of intersection where the crash occurred.

Take-Home Message:
Most fatal crashes occurred at locations that were not intersections, as shown by the large number of blue markers. Four-way intersections and T-intersections also account for a notable number of crashes, while crashes at roundabouts and Y-intersections are relatively uncommon. The map suggests that roadway safety efforts should focus not only on intersections but also on road segments between intersections, where many fatal crashes occur.

### Light Condition Crash Map
![Light Condition Crash Map](images/image-2.png)

Technique:
This visualization uses an interactive Folium map to display fatal crash locations across Iowa. Each crash is plotted using latitude and longitude coordinates from the FARS dataset. Marker colors represent the lighting conditions reported at the time of the crash.

Take-Home Message:
Most fatal crashes occurred during daylight conditions, as indicated by the large number of green markers. However, a substantial number of crashes also occurred during dark conditions, both on lighted and unlighted roadways. This suggests that crash risk exists throughout the day and highlights the importance of roadway visibility and driver awareness under different lighting conditions.

### Collision Crash Map
![Collision Crash Map](images/image-3.png)

Technique:
This visualization uses an interactive Folium map to display fatal crash locations across Iowa. Each crash is plotted using latitude and longitude coordinates from the FARS dataset. Marker colors represent the type of collision reported for each crash.

Take-Home Message:
The map shows that crashes occur throughout Iowa and involve a variety of collision types. The large number of green markers indicates that single-vehicle, unknown, or other collision types make up a substantial portion of fatal crashes. Angle collisions, head-on collisions, and front-to-rear collisions are also common and are distributed across both urban and rural areas. Mapping collision types helps identify crash patterns and supports efforts to improve roadway safety.

### Fatalities Map
![Fatalities Map](images/image.png)

Technique:
This visualization uses an interactive Folium map to display fatal crash locations across Iowa. Each crash is plotted using latitude and longitude coordinates from the FARS dataset. Marker colors represent the number of fatalities associated with each crash.

Take-Home Message:
Most fatal crashes in Iowa involved a single fatality, as shown by the large number of green markers across the state. Crashes involving two fatalities are less common, while crashes resulting in three or more fatalities are relatively rare. The map highlights that severe crashes can occur throughout Iowa, but multiple-fatality crashes occur much less frequently than single-fatality incidents.

### Weather Condition Map
![Weahter Condition Map](images/image-4.png)

Technique:
This visualization uses an interactive Folium map to display fatal crash locations across Iowa. Each crash is plotted using latitude and longitude coordinates from the FARS dataset. Marker colors represent the weather conditions reported at the time of the crash.

Take-Home Message:
Most fatal crashes occurred during clear weather conditions, as indicated by the large number of green markers across the state. Crashes also occurred during cloudy, rainy, snowy, and foggy conditions, but these were less common. The map suggests that fatal crashes are not limited to adverse weather and often occur during normal driving conditions, highlighting the importance of safe driving practices regardless of the weather.