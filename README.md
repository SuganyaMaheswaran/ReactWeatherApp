# React Weather App

A small Create React App project that displays weather information (client-side). This repository contains the source, instructions to run locally, and a Docker setup to build a production image served by Nginx.

## Features
- Simple weather UI (components under `src/components`)
- Development server via `npm start`
- Production build served by Nginx in a Docker container

## Prerequisites
- Node.js 16+ and npm
- Docker (optional, for container builds)

## Local development

1. Install dependencies

```bash
npm install
```

2. Run the dev server (hot-reload)

```bash
npm start
```

The app will open at `http://localhost:3000` by default.

## Run tests

```bash
npm test
```

## Build for production

```bash
npm run build
```

This creates an optimized production build in the `build/` directory.

## Docker

This repository includes a multi-stage `Dockerfile` that builds the app and serves the static files with Nginx.

Build the image:

```bash
docker build -t react-weather-app .
```

Run the container (maps port 80 in container to host port 3000):

```bash
docker run --rm -p 3000:80 react-weather-app
```

Then open `http://localhost:3000` in your browser.

## Files of interest
- Source: `src/`
- App entry: `src/index.js`
- Main component: `src/App.js`
- Components: `src/components/`

## Notes
- If your project requires environment variables for a weather API key, do not commit `.env` to version control. When using Docker, provide runtime environment variables or bake them into a build-time step according to your security requirements.

If you want, I can also build the Docker image locally and verify it runs—would you like me to do that?
This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.<br />
Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

The page will reload if you make edits.<br />
You will also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.<br />
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.<br />
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.<br />
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can’t go back!**

If you aren’t satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you’re on your own.

You don’t have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn’t feel obligated to use this feature. However we understand that this tool wouldn’t be useful if you couldn’t customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: https://facebook.github.io/create-react-app/docs/code-splitting

### Analyzing the Bundle Size

This section has moved here: https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size

### Making a Progressive Web App

This section has moved here: https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app

### Advanced Configuration

This section has moved here: https://facebook.github.io/create-react-app/docs/advanced-configuration

### Deployment

This section has moved here: https://facebook.github.io/create-react-app/docs/deployment

### `npm run build` fails to minify

This section has moved here: https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify
