# Weather Finder

A small React weather application that shows the current conditions for a searched city or the user's current location using the OpenWeather API.

## Live Demo and Repository

- Live demo: https://react-weather-app-suganya1990.vercel.app/
- GitHub repository: https://github.com/SuganyaMaheswaran/ReactWeatherApp

## Overview

This app helps users quickly check current weather information without leaving the page. It supports both manual city search and automatic location detection, making it easy to get weather details for a place you are visiting or for your current area.

## Features

- Search for current weather by entering a city and country
- Automatically detect the user's current location when the app loads using the browser's Geolocation API
- Display current temperature, humidity, and weather description
- Show a clear error message when the entered values are invalid
- Use a simple Bootstrap-based layout for quick readability

## Tech Stack

- React 16.13.1
- React DOM 16.13.1
- Create React App 3.4.1
- Bootstrap 3.3.7
- OpenWeather API (current weather endpoint)
- Browser Geolocation API (`navigator.geolocation`)
- Testing Library: `@testing-library/react` 9.5.0, `@testing-library/jest-dom` 4.2.4, `@testing-library/user-event` 7.2.1

> Note: The project also includes `react-geolocated` and `react-native-geolocation-service` in `package.json`, but the app source currently uses the browser's native Geolocation API directly rather than those libraries.

## Getting Started

1. Clone the repository:

```bash
git clone https://github.com/SuganyaMaheswaran/ReactWeatherApp.git
cd ReactWeatherApp
```

2. Install dependencies:

```bash
npm install
```

3. Start the development server:

```bash
npm start
```

The app will run in development mode at http://localhost:3000.

## Build and Test

Build for production:

```bash
npm run build
```

Run the test suite:

```bash
npm test -- --watch=false
```

## Author

**Suganya Maheswaran**

- GitHub: https://github.com/SuganyaMaheswaran
- LinkedIn: https://www.linkedin.com/in/suganyaaa/
