# Microclimate Dashboard

> A compact React dashboard for visualizing temperature, humidity, and CO₂ readings.

![React](https://img.shields.io/badge/React-UI-149ECA?logo=react&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-Realtime_Database-FFCA28?logo=firebase&logoColor=black)

## Overview

The dashboard subscribes to Firebase Realtime Database data and presents environmental values as individual sensor cards. Its interface also includes a live clock, unit labels and loading states.

| Feature | Description |
| --- | --- |
| Temperature and humidity | Displays values received from the data source |
| CO₂ display | Normalizes available sensor input and animates the displayed value |
| Demonstration fallback | Generates illustrative values when CO₂ data is unavailable; these are not measurements |
| Realtime refresh | A Firebase subscription updates the display without reloading the page |

The fallback and smoothing are UI demonstration logic. The application is not a calibrated air-quality instrument or an emergency alarm.

## Stack

- React and Create React App (`react-scripts`)
- Firebase Realtime Database
- CSS and inline SVG icons
- React Testing Library

## Project layout

```text
src/
  App.js        Dashboard, data subscription and sensor cards
  App.css       Dashboard layout and visual styling
  App.test.js   Rendering test
  index.js      Application entry point
public/         Browser icons and app metadata
```

## Run locally

Prerequisites: Node.js and npm. Use an isolated Firebase project with synthetic sample readings. Review the existing Firebase configuration in `src/App.js` and point it to your authorized test database before starting the app.

```bash
npm install
npm start
```

Open the development URL printed in the terminal.

| Command | Purpose |
| --- | --- |
| `npm start` | Start the development server |
| `npm test` | Run the configured UI test runner |
| `npm run build` | Generate the static production build |

Use local or mocked data for tests. Database access rules and sensor calibration belong to the data-source configuration and are separate from this frontend.
