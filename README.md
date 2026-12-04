<p align="center">
  <img src="assets/images/icon.png" alt="Fit4Fitness app icon" width="110">
</p>

<h1 align="center">Fit4Fitness</h1>

<p align="center"><b>Learn why you train. Reach your goals.</b></p>

<p align="center">
  <a href="https://apps.apple.com/us/app/fit4fitness/id6758915390">Download on the App Store</a>
</p>

---

Fit4Fitness is a fitness app that teaches you *why* you train, not just *what* you did. It combines workout tracking, nutrition, and progress analytics with short lessons and games, so users understand the reasoning behind every exercise.

I designed, built, and published it to the App Store by myself, writing about 26,000 lines of TypeScript.

## Features

**Workouts**
- Strength, hypertrophy, power, and cardio training
- Custom workout builder with supersets and dropsets
- Guided workout mode with timers, haptic feedback, and audio cues
- Exercise library with instructions and interactive muscle diagrams
- Import workouts and create custom exercises

**Nutrition**
- Personalized macro targets based on your goal
- Food database, macro breakdowns, and recipe collection
- Water and sleep logging

**Progress**
- Workout history and personal records
- Muscle-volume heat map and soreness tracker
- Leveling system that rewards consistency

**Learn by playing**
- Fitness trivia with categories and difficulty levels
- Fitness bingo and Jeopardy-style games

**Account**
- Sign up and log in, with data synced across devices
- Onboarding that sets goals and profile details
- lb/kg unit toggle and light/dark themes

## Tech stack

| Area | Tools |
| --- | --- |
| Language | TypeScript |
| Framework | React Native, Expo |
| Navigation | Expo Router (file-based routing) |
| Backend | Supabase: authentication and PostgreSQL database |
| Local storage | AsyncStorage |
| Graphics and animation | react-native-svg, react-native-body-highlighter, Reanimated |
| Device features | Expo Haptics, Expo Audio, Image Picker |
| Builds and release | Expo Application Services (EAS) |

## How it works

- **Data:** workouts, workout sessions, nutrition logs, and saved recipes are stored in Supabase PostgreSQL tables. The SQL table definitions are in the project root.
- **Security:** every table uses Row Level Security, so each user can read and write only their own data (see `supabase/migrations`). The Supabase anon key in the app is public by design.
- **Sessions:** logins are saved on the device with AsyncStorage, so users stay signed in between launches.
- **Local caching:** user data and settings are also cached on the device with AsyncStorage, so screens load quickly.

## Project structure

```
app/
  (tabs)/        Main tab screens
  auth/          Sign in and sign up
  onboarding/    Goal and profile setup
  games/         Trivia, bingo, and Jeopardy
  components/    Workout builder, executor, muscle diagrams, macro wheel, and more
  lib/           Data stores, Supabase client, exercise and food data
components/      Shared UI components
hooks/           Theme and color-scheme hooks
supabase/        Database migrations and security policies
```

## Run it locally

You need Node.js and the Expo CLI.

```bash
npm install
npx expo start
```

Then press `i` to open the iOS simulator, or scan the QR code with the Expo Go app.

## Author

Built by **Ava Glosny**, Computer Science student at Florida Polytechnic University.

[Portfolio](https://ava-glosny.github.io) · [LinkedIn](https://www.linkedin.com/in/ava-glosny-3617a7298/) · [GitHub](https://github.com/ava-glosny)
