# iHike – System Context Analysis

## Project Overview
iHike is a web application that provides an interactive map of hiking trails across New York. The platform allows users to easily discover trails, view essential details (such as trail length, estimated completion time, and location), and search or filter based on preferences. Administrators manage the trail information to ensure accuracy, while the system connects to external data sources to provide map functionality. The purpose of iHike is to create a clean, user-friendly platform for hikers to plan their outdoor activities efficiently.

## High Level Context Analysis Diagram
<img width="1536" height="1024" alt="ihike HLCAD" src="https://github.com/user-attachments/assets/3767a6a2-79d8-44cc-9afd-d16b3f645816" />


## External Actors

### Primary Users
- **Hikers**: Explore and search hiking trails, view trail details, and filter options to find suitable trails based on distance or location.

### Secondary Users
- **Administrators**: Manage the trail database by adding, updating, or removing trail information to ensure the app reflects accurate and up-to-date details.

### External Systems
- **Map Provider / Trail Database**: Supplies map data and trail-related information that integrates into the application’s interactive map feature.

## Identified Epics
Based on our context analysis, we’ve identified these major functionality areas:

1. **Interactive Trail Map**: Display an interactive map of New York hiking trails with clickable points/paths.  
2. **Trail Information Management**: Provide trail details (name, length, estimated completion time, location) and allow admins to update/manage this information.  
3. **Search & Filter Functionality**: Allow users to search and filter trails by distance or location to find trails suited to their needs.

## Information Flows
- **Hikers → iHike System**: Search criteria, trail selection requests  
- **iHike System → Hikers**: Trail details, filtered search results, interactive map display  
- **Administrators → iHike System**: Trail updates (additions, edits, deletions)  
- **iHike System → Administrators**: Confirmation of updates, management dashboard  
- **iHike System ↔ Map Provider / Trail Database**: Data exchange to pull map and trail information for display, as well as store updated trail data
