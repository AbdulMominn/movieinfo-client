# MovieInfo Client

A JavaScript frontend for viewing and updating MovieInfo director records.

## Overview

The client renders a web page and sends HTTP requests to the MovieInfo backend. Webpack bundles the JavaScript and SCSS assets.

## Technology stack

- JavaScript
- Webpack and webpack-dev-server
- Bootstrap and SCSS
- npm

## Key features

- Load director details from the backend
- Submit director updates through the API
- Bundle styles and page assets with Webpack

## Architecture

The entry point imports the styles and director page logic. API request functions live in `src/js/fetch-calls.js`, separating HTTP calls from page behavior.

## Local setup

Install Node.js and npm, then run from the repository root

```bash
npm ci
```

The client expects a compatible MovieInfo backend. Review the backend base URL in `src/js/fetch-calls.js` before using the director workflows.

## Run

```bash
npm start
```

The Webpack development server is configured for port 9000.

To build the bundle

```bash
npm run build
```

## Checks

```bash
npm run lint
npm run format
```

The format script checks formatting.

## Project structure

```text
src/
  index.js           Webpack entry point
  html/index.html    Page template
  js/directors.js    Director page behavior
  js/fetch-calls.js  Backend requests
  css/               SCSS styles
webpack.config.js    Bundler configuration
```
