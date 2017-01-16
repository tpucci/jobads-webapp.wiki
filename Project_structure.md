# Project structure

## src directory

src directory contains all files (mostly JSX files) needed to build the React App. App is built and piped to the public directory.

## api directory

api directory contains all files (mostly JS files) needed to start and run the NodeJS Express server.

## public* directory

public directory contains all files that can be accessed by the client. The directory does not appear in the repo : build it with either `gulp watch` (development) or `gulp build` (production).