# ParkPal

## Table of Contents

1. [Overview](#overview)
2. [Product Spec](#product-spec)
3. [Wireframes](#wireframes)
4. [Schema](#schema)

## Overview

### Description

ParkPal is an iOS application that allows users to explore theme parks throughout Florida, check live ride wait times, save their favorite attractions, and plan upcoming park visits.

As someone who lives in Florida and enjoys visiting theme parks, I wanted to create an app where users can access information about different theme parks in one place instead of having to download a separate app for each park.

The app will aim to include parks from Walt Disney World, Universal Orlando, SeaWorld, Busch Gardens, LEGOLAND, Fun Spot America, and other theme parks throughout Florida. ParkPal will use the Queue-Times API to retrieve live ride wait times and attraction availability for supported parks.

### App Evaluation

- **Category:** Travel and Entertainment.
- **Mobile:** ParkPal is designed as an iOS mobile application. Users can easily access ride information from their phones while visiting theme parks.
- **Story:** The app helps users spend less time waiting in lines and make better use of their time by checking ride wait times and planning which attractions they want to visit.
- **Market:** Florida residents, tourists, families, annual passholders, and anyone who enjoys visiting theme parks.
- **Habit:** Users can use the app when planning upcoming trips or multiple times throughout their theme park visits.
- **Scope:** The main focus of the app is exploring Florida theme parks, displaying live ride wait times, saving favorite attractions, and planning upcoming visits. Additional features can be added in future versions.

## Product Spec

### 1. User Stories (Required and Optional)

**Required Must-have Stories**

- [ ] User can browse theme parks throughout Florida.
- [ ] User can search for a specific theme park.
- [ ] User can select a theme park and view its attractions.
- [ ] User can view live ride wait times for supported parks.
- [ ] User can see whether an attraction is open or closed when data is available.
- [ ] User can refresh ride wait times.
- [ ] User can add and remove favorite attractions.
- [ ] User can view saved favorite attractions.
- [ ] User can create, edit, and delete upcoming theme park trips.
- [ ] User can view a countdown until an upcoming trip.
- [ ] User can access saved favorites and trips after closing the app.

**Optional Nice-to-have Stories**

- [ ] User can sort attractions by shortest wait time.
- [ ] User can create a personalized attraction checklist.
- [ ] User can mark attractions as completed.
- [ ] User can view weather information for a selected theme park.
- [ ] User can view theme park locations on a map.
- [ ] User can track expenses for upcoming trips.
- [ ] User can filter theme parks by resort or company.

### 2. Screen Archetypes

- [ ] **Home Screen**
  - User can view upcoming theme park trips.
  - User can see a countdown until their next visit.
  - User can access featured theme parks.

- [ ] **Explore Parks Screen**
  - User can browse theme parks throughout Florida.
  - User can search for a specific theme park.
  - User can select a park to view its attractions.

- [ ] **Park Details Screen**
  - User can view information about the selected theme park.
  - User can view live ride wait times where available.
  - User can see whether attractions are open or closed when data is available.
  - User can refresh attraction information.
  - User can select an attraction to view more information.

- [ ] **Attraction Details Screen**
  - User can view the attraction name and associated theme park.
  - User can view its current wait time and availability when supported.
  - User can add or remove the attraction from favorites.

- [ ] **Favorites Screen**
  - User can view saved favorite attractions.
  - User can select a favorite attraction to view its information.
  - User can remove attractions from favorites.

- [ ] **My Trips Screen**
  - User can view upcoming theme park trips.
  - User can view trip countdowns.
  - User can create, edit, or delete a trip.

- [ ] **Create/Edit Trip Screen**
  - User can enter a trip name.
  - User can select a theme park.
  - User can select a visit date.
  - User can save changes to the trip.

### 3. Navigation

**Tab Navigation** (Tab to Screen)

- [ ] Home
- [ ] Explore Parks
- [ ] Favorites
- [ ] My Trips

**Flow Navigation** (Screen to Screen)

- [ ] **Home Screen**
  - Leads to Park Details Screen.
  - Leads to My Trips Screen.

- [ ] **Explore Parks Screen**
  - Leads to Park Details Screen.

- [ ] **Park Details Screen**
  - Leads to Attraction Details Screen.
  - Returns to Explore Parks Screen.

- [ ] **Attraction Details Screen**
  - Returns to Park Details Screen.
  - Returns to Favorites Screen when opened from Favorites.

- [ ] **Favorites Screen**
  - Leads to Attraction Details Screen.

- [ ] **My Trips Screen**
  - Leads to Create/Edit Trip Screen.

- [ ] **Create/Edit Trip Screen**
  - Returns to My Trips Screen after saving or canceling.

## Wireframes

Hand-sketched wireframes will be added here.

### [BONUS] Digital Wireframes & Mockups

Digital wireframes and mockups will be added here.

### [BONUS] Interactive Prototype

An interactive prototype walkthrough will be added here.

## Schema

### Models

**Park**

| **Property** | **Type** | **Description** |
| ------------ | -------- | --------------- |
| id | String | Unique identifier for each theme park |
| name | String | Name of the theme park |
| resort | String | Resort or company associated with the park |
| location | String | Location of the theme park |
| imageName | String | Image representing the theme park |
| apiID | Int? | Queue-Times API identifier, if available |

**Attraction**

| **Property** | **Type** | **Description** |
| ------------ | -------- | --------------- |
| id | String | Unique identifier for each attraction |
| parkID | String | Identifier of the associated theme park |
| name | String | Name of the attraction |
| waitTime | Int? | Current wait time in minutes, if available |
| isOpen | Bool? | Whether the attraction is open or closed, if available |
| lastUpdated | String? | Time of the most recent update |
| isFavorite | Bool | Whether the attraction is saved as a favorite |

**Trip**

| **Property** | **Type** | **Description** |
| ------------ | -------- | --------------- |
| id | UUID | Unique identifier for each trip |
| name | String | Name of the planned trip |
| parkID | String | Identifier of the selected theme park |
| visitDate | Date | Date of the upcoming park visit |

### Networking

**Home Screen**

- Retrieve upcoming trips from local storage.
- Display featured Florida theme parks.

**Explore Parks Screen**

- [GET] https://queue-times.com/parks.json
- Retrieve supported theme parks and their identifiers.
- Match supported parks with the Florida theme park directory.

**Park Details Screen**

- [GET] https://queue-times.com/parks/{park_id}/queue_times.json
- Retrieve attraction names, live wait times, attraction availability, and update times.

**Attraction Details Screen**

- [GET] https://queue-times.com/parks/{park_id}/queue_times.json
- Retrieve updated information for the selected attraction when available.

**Favorites Screen**

- Retrieve saved favorite attractions from local storage.
- Retrieve updated wait times from the associated parks when available.

**My Trips Screen**

- Retrieve upcoming trips from local storage.
- No external network request is required.

**Create/Edit Trip Screen**

- Save or update trip information using local storage.
- No external network request is required.

**API Documentation**

- Queue-Times API: https://queue-times.com/en-US/pages/api
- ParkPal will use URLSession to retrieve JSON data from the API.
- A clickable "Powered by Queue-Times.com" credit will be displayed inside the application.
- Parks without API support can still be included in the park directory, but live wait times will be displayed as unavailable.
EOFcat > README.md <<'EOF'
# ParkPal

## Table of Contents

1. [Overview](#overview)
2. [Product Spec](#product-spec)
3. [Wireframes](#wireframes)
4. [Schema](#schema)

## Overview

### Description

ParkPal is an iOS application that allows users to explore theme parks throughout Florida, check live ride wait times, save their favorite attractions, and plan upcoming park visits.

As someone who lives in Florida and enjoys visiting theme parks, I wanted to create an app where users can access information about different theme parks in one place instead of having to download a separate app for each park.

The app will aim to include parks from Walt Disney World, Universal Orlando, SeaWorld, Busch Gardens, LEGOLAND, Fun Spot America, and other theme parks throughout Florida. ParkPal will use the Queue-Times API to retrieve live ride wait times and attraction availability for supported parks.

### App Evaluation

- **Category:** Travel and Entertainment.
- **Mobile:** ParkPal is designed as an iOS mobile application. Users can easily access ride information from their phones while visiting theme parks.
- **Story:** The app helps users spend less time waiting in lines and make better use of their time by checking ride wait times and planning which attractions they want to visit.
- **Market:** Florida residents, tourists, families, annual passholders, and anyone who enjoys visiting theme parks.
- **Habit:** Users can use the app when planning upcoming trips or multiple times throughout their theme park visits.
- **Scope:** The main focus of the app is exploring Florida theme parks, displaying live ride wait times, saving favorite attractions, and planning upcoming visits. Additional features can be added in future versions.

## Product Spec

### 1. User Stories (Required and Optional)

**Required Must-have Stories**

- [ ] User can browse theme parks throughout Florida.
- [ ] User can search for a specific theme park.
- [ ] User can select a theme park and view its attractions.
- [ ] User can view live ride wait times for supported parks.
- [ ] User can see whether an attraction is open or closed when data is available.
- [ ] User can refresh ride wait times.
- [ ] User can add and remove favorite attractions.
- [ ] User can view saved favorite attractions.
- [ ] User can create, edit, and delete upcoming theme park trips.
- [ ] User can view a countdown until an upcoming trip.
- [ ] User can access saved favorites and trips after closing the app.

**Optional Nice-to-have Stories**

- [ ] User can sort attractions by shortest wait time.
- [ ] User can create a personalized attraction checklist.
- [ ] User can mark attractions as completed.
- [ ] User can view weather information for a selected theme park.
- [ ] User can view theme park locations on a map.
- [ ] User can track expenses for upcoming trips.
- [ ] User can filter theme parks by resort or company.

### 2. Screen Archetypes

- [ ] **Home Screen**
  - User can view upcoming theme park trips.
  - User can see a countdown until their next visit.
  - User can access featured theme parks.

- [ ] **Explore Parks Screen**
  - User can browse theme parks throughout Florida.
  - User can search for a specific theme park.
  - User can select a park to view its attractions.

- [ ] **Park Details Screen**
  - User can view information about the selected theme park.
  - User can view live ride wait times where available.
  - User can see whether attractions are open or closed when data is available.
  - User can refresh attraction information.
  - User can select an attraction to view more information.

- [ ] **Attraction Details Screen**
  - User can view the attraction name and associated theme park.
  - User can view its current wait time and availability when supported.
  - User can add or remove the attraction from favorites.

- [ ] **Favorites Screen**
  - User can view saved favorite attractions.
  - User can select a favorite attraction to view its information.
  - User can remove attractions from favorites.

- [ ] **My Trips Screen**
  - User can view upcoming theme park trips.
  - User can view trip countdowns.
  - User can create, edit, or delete a trip.

- [ ] **Create/Edit Trip Screen**
  - User can enter a trip name.
  - User can select a theme park.
  - User can select a visit date.
  - User can save changes to the trip.

### 3. Navigation

**Tab Navigation** (Tab to Screen)

- [ ] Home
- [ ] Explore Parks
- [ ] Favorites
- [ ] My Trips

**Flow Navigation** (Screen to Screen)

- [ ] **Home Screen**
  - Leads to Park Details Screen.
  - Leads to My Trips Screen.

- [ ] **Explore Parks Screen**
  - Leads to Park Details Screen.

- [ ] **Park Details Screen**
  - Leads to Attraction Details Screen.
  - Returns to Explore Parks Screen.

- [ ] **Attraction Details Screen**
  - Returns to Park Details Screen.
  - Returns to Favorites Screen when opened from Favorites.

- [ ] **Favorites Screen**
  - Leads to Attraction Details Screen.

- [ ] **My Trips Screen**
  - Leads to Create/Edit Trip Screen.

- [ ] **Create/Edit Trip Screen**
  - Returns to My Trips Screen after saving or canceling.

## Wireframes

Hand-sketched wireframes will be added here.

### [BONUS] Digital Wireframes & Mockups

Digital wireframes and mockups will be added here.

### [BONUS] Interactive Prototype

An interactive prototype walkthrough will be added here.

## Schema

### Models

**Park**

| **Property** | **Type** | **Description** |
| ------------ | -------- | --------------- |
| id | String | Unique identifier for each theme park |
| name | String | Name of the theme park |
| resort | String | Resort or company associated with the park |
| location | String | Location of the theme park |
| imageName | String | Image representing the theme park |
| apiID | Int? | Queue-Times API identifier, if available |

**Attraction**

| **Property** | **Type** | **Description** |
| ------------ | -------- | --------------- |
| id | String | Unique identifier for each attraction |
| parkID | String | Identifier of the associated theme park |
| name | String | Name of the attraction |
| waitTime | Int? | Current wait time in minutes, if available |
| isOpen | Bool? | Whether the attraction is open or closed, if available |
| lastUpdated | String? | Time of the most recent update |
| isFavorite | Bool | Whether the attraction is saved as a favorite |

**Trip**

| **Property** | **Type** | **Description** |
| ------------ | -------- | --------------- |
| id | UUID | Unique identifier for each trip |
| name | String | Name of the planned trip |
| parkID | String | Identifier of the selected theme park |
| visitDate | Date | Date of the upcoming park visit |

### Networking

**Home Screen**

- Retrieve upcoming trips from local storage.
- Display featured Florida theme parks.

**Explore Parks Screen**

- [GET] https://queue-times.com/parks.json
- Retrieve supported theme parks and their identifiers.
- Match supported parks with the Florida theme park directory.

**Park Details Screen**

- [GET] https://queue-times.com/parks/{park_id}/queue_times.json
- Retrieve attraction names, live wait times, attraction availability, and update times.

**Attraction Details Screen**

- [GET] https://queue-times.com/parks/{park_id}/queue_times.json
- Retrieve updated information for the selected attraction when available.

**Favorites Screen**

- Retrieve saved favorite attractions from local storage.
- Retrieve updated wait times from the associated parks when available.

**My Trips Screen**

- Retrieve upcoming trips from local storage.
- No external network request is required.

**Create/Edit Trip Screen**

- Save or update trip information using local storage.
- No external network request is required.

**API Documentation**

- Queue-Times API: https://queue-times.com/en-US/pages/api
- ParkPal will use URLSession to retrieve JSON data from the API.
- A clickable "Powered by Queue-Times.com" credit will be displayed inside the application.
- Parks without API support can still be included in the park directory, but live wait times will be displayed as unavailable.
