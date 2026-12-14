# Steering Wheel — Phone-to-PC Racing Controller

A responsive React and Tailwind CSS remake of the supplied USERDES framework and cockpit wireframe.

## Run locally

```bash
npm install
npm run dev
```

## Features

- Reusable React components with props and object destructuring.
- Mode tabs, mobile navigation, steering drag/keyboard input, pedal press states, calibration, inversion, and a showcase carousel.
- Device-orientation permission flow for supported browsers.
- Controlled receiver settings form with a configurable steering lock.
- Telemetry and setup FAQ content rendered from arrays of objects.

The interface runs in local demo mode. A compatible PC receiver is required to send controls to a game; this project does not include that receiver.

## Tech

- React + Vite
- Tailwind CSS via `@tailwindcss/vite`
