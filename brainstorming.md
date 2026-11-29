# ParkPal - App Idea Brainstorming

## Initial Brainstorming Ideas

1. **ParkPal:** An app that allows users to explore theme parks throughout Florida, check live ride wait times, save favorite attractions, and plan upcoming park visits.

2. **FitTrack:** A fitness app that allows users to create workout routines, log exercises, set fitness goals, and track their progress.

3. **MatchDay:** A soccer app that allows users to follow their favorite teams, check scores, view upcoming matches, and make score predictions.

4. **BudgetBuddy:** A personal finance app that helps users keep track of their income, expenses, monthly bills, and savings goals.

5. **OwlPlanner:** An app designed for college students to keep track of assignments, exams, courses, and upcoming deadlines.

6. **PetPal:** An app that helps pet owners manage feeding schedules, walks, veterinary appointments, and other responsibilities.

## Evaluation of Top 3 Ideas

### 1. ParkPal

- **Description:** A theme park companion app that provides live ride wait times, attraction availability, favorites, and trip planning for theme parks throughout Florida.
- **Category:** Travel and Entertainment.
- **Mobile:** Users can easily check ride wait times from their phones while walking around a theme park.
- **Story:** Helps users spend less time waiting in lines and make better use of their time at theme parks.
- **Market:** Florida residents, tourists, families, and theme park enthusiasts.
- **Habit:** Users would use the app when planning a trip or throughout their visit to a theme park.
- **Scope:** Users can browse parks, check live wait times where available, save favorite attractions, and plan upcoming visits. The Queue-Times API will be used to retrieve supported park data.

### 2. FitTrack

- **Description:** A fitness tracking app that allows users to log workouts and monitor their fitness progress.
- **Category:** Health and Fitness.
- **Mobile:** Users can record their workouts directly from their phones while at the gym.
- **Story:** Helps users stay consistent with their workouts and reach their personal fitness goals.
- **Market:** Gym members, athletes, and anyone interested in improving their fitness.
- **Habit:** Users could use the app daily or whenever they work out.
- **Scope:** The app would include workout routines, exercise logging, workout history, and progress tracking. Most of the information could be stored locally.

### 3. MatchDay

- **Description:** A soccer app that allows users to follow teams, view match results, check upcoming games, and make score predictions.
- **Category:** Sports and Entertainment.
- **Mobile:** Users can quickly check matches and scores from their phones wherever they are.
- **Story:** Helps soccer fans stay updated with their favorite teams and makes following matches more interactive.
- **Market:** Soccer fans and individuals who follow different soccer leagues.
- **Habit:** Users could use the app daily or whenever their favorite teams are playing.
- **Scope:** The app would include live scores, upcoming matches, favorite teams, and predictions. An external sports API would be needed for live information.

## Final App Idea

**Selected App: ParkPal**

We decided to choose ParkPal because Florida has many different theme parks that both residents and tourists visit throughout the year. One of the biggest problems when visiting a theme park is spending too much time waiting in lines and not knowing which attractions to visit next.

Our goal is to create an app where users can explore different Florida theme parks, check live ride wait times, save their favorite attractions, and plan upcoming visits all in one place.

The app will aim to include parks from Walt Disney World, Universal Orlando, SeaWorld, Busch Gardens, LEGOLAND, Fun Spot America, and other theme parks throughout Florida.

We also chose this idea because we can use the Queue-Times API to retrieve ride wait times without having to create our own backend. This allows us to focus on developing the user interface, navigation, and other features using SwiftUI while gaining more experience working with real-time data.

Live wait times will depend on the availability of data for each park.

## Planned API

Queue-Times API: https://queue-times.com/en-US/pages/api
