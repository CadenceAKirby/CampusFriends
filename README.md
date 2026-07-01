# Campus Friends

Campus Friends is a full-stack TypeScript project with a React frontend and a Node.js/Express backend. The app lets a user pick a profile, manage their friends list, build a class schedule, and view campus walking routes on an interactive map.

## Tech Stack

- React 18
- TypeScript
- Node.js
- Express
- Webpack Dev Server

## Project Structure

- `client/`: React frontend
- `server/`: Node.js/Express API and pathfinding logic

## Prerequisites

- Node.js 18+ recommended
- `npm`

## Installation

Install dependencies for both the client and server:

```bash
cd server
npm install
cd ../client
npm install
```

## Running the Project

Start the backend first:

```bash
cd server
npm start
```

This starts the Express server on `http://localhost:8088`.

In a second terminal, start the React client:

```bash
cd client
npm start
```

This starts the frontend on `http://localhost:8080`.

The client is configured to proxy `/api` requests to the backend on port `8088`.

## How to Use

1. Open `http://localhost:8080` in your browser.
2. Choose a user from the dropdown on the login screen.
3. From the main menu, choose one of the following:

- `friends`: Select which users are your friends and save the list.
- `schedule`: Add classes by time, building, and name, then save the schedule.
- `map`: Choose a class transition time to view the shortest walking path between buildings.

### Notes About App Behavior

- Friend and schedule data are stored in memory on the server, so they reset when the backend restarts.
- The map view only works after a schedule has at least two class entries.
- Nearby friends appear only when friendship is mutual and both users have compatible walking times in their saved schedules.

## Available Scripts

### Client

```bash
cd client
npm start
npm run build
npm test
npm run lint
```

### Server

```bash
cd server
npm start
npm run build
npm test
npm run lint
```

## Features

- React UI for user selection, friend management, and schedule editing
- Node.js/Express REST API for buildings, friends, schedules, and shortest-path queries
- Interactive campus map rendering with SVG overlays
- TypeScript pathfinding and nearby-friend detection logic
