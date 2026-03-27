# ⚡ FitTrack React

Workout and calorie tracker built with React. Per-set weight logging, calories burnt via API, weekly charts.

## Setup

```bash
npm install
npm run dev
```

Then open http://localhost:5173

## API Key Setup (for calories burnt feature)

1. Go to https://api-ninjas.com and sign up (free)
2. Copy your API key from the dashboard
3. Open `src/components/Workouts.jsx`
4. Replace `'YOUR_API_NINJAS_KEY'` on line 7 with your key:

```js
const API_KEY = 'abc123yourkey'
```

When you log an exercise, it calls the API Ninjas `/v1/caloriesburned` endpoint
with the exercise name and duration (in minutes). The estimated calories burnt
shows up on the workout card as 🔥 250 kcal burnt.

## File Structure

```
src/
  App.jsx          - root component, sidebar, tab switching
  main.jsx         - entry point
  index.css        - all styles
  storage.js       - localStorage helpers
  utils.js         - makeId, exercise list, templates
  components/
    Dashboard.jsx  - stats, chart, suggestions
    Workouts.jsx   - exercise form, per-set table, API call
    Calories.jsx   - meal logging, goals
```

## Features

- Log exercises with per-set individual weights and reps
- Live volume calculation per set
- **API call to get estimated calories burnt** per exercise
- Exercise autocomplete (40+ exercises)
- Quick templates: Push / Pull / Legs / Cardio
- Filter workouts by category + search + date
- Calorie and protein tracking with progress bars
- Daily goals
- 7-day bar chart (calories or workouts)
- Streak counter
- Smart suggestions
- Dark / Light mode
- All data saved to localStorage
