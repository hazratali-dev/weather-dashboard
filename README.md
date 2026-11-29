# Atmos — Weather Dashboard

A production-style weather dashboard built using:

- HTML5
- CSS3
- Vanilla JavaScript
- ES Modules
- Open-Meteo API
- Canvas API
- localStorage
- Geolocation API

## Features

- City search with autocomplete.
- Keyboard navigation.
- Current weather conditions.
- Hourly weather forecast.
- Custom Canvas temperature chart.
- 7-day forecast.
- Temperature and wind unit conversion.
- Favorite cities.
- Recent searches.
- Last viewed city restoration.
- Dark and light mode.
- Dynamic weather themes.
- Geolocation support.
- API response caching for 10 minutes.
- AbortController for request cancellation.
- Responsive layout.

## Requirements

- Modern web browser.
- Internet connection.
- No API key required.

## Getting Started

1. Download or clone this project.
2. Open the project folder in VS Code.
3. Start a local development server.
4. Open index.html through the server.

You can use the VS Code Live Server extension.

Do not open index.html directly using file://.
ES modules and browser security restrictions may prevent
some features from working correctly.

## API Documentation

Forecast:
https://open-meteo.com/en/docs

Geocoding:
https://open-meteo.com/en/docs/geocoding-api

## Project Structure

weather-dashboard/
├── index.html
├── css/
└── js/

## Architecture

main.js:
Application controller.

api.js:
API communication and data caching.

ui.js:
DOM rendering.

storage.js:
localStorage operations.

utils.js:
Reusable utility functions.

chart.js:
Canvas-based temperature visualization.

## Learning Objectives

- Semantic HTML.
- CSS Grid and Flexbox.
- CSS Variables.
- ES Modules.
- Async/Await.
- Fetch API.
- AbortController.
- DOM manipulation.
- Event delegation.
- localStorage.
- Canvas API.
- Geolocation API.
- Responsive design.

## License

Educational project.
Weather data provided by Open-Meteo.
