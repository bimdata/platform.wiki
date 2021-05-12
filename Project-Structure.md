# Project Structure

Here is a description of the global project structure.

## Directory Structure

#### Root directory

The project root directory contains the following folders:

- `public/`: application static assets directory. The content of this folder will
  be copied as is in the `dist/` folder when building. Notably, this is where you
  will find the app entry point: `index.html`.

- `src/`: application sources directory. This is where the actual code of the app live.

- `tests/`: application tests directory. This directory contain all the code related to
  both unit and end-to-end tests.

#### Source directory

The `src/` directory is divided into several sub-directories:
  
- `components/`: reusable components

- `config/`: some config objects

- `i18n/`: internationalization configuration

- `router/`: application routing definition / configuration

- `server/`: server interface code

- `state/`: application state composables

- `styles/`: globally shared styles

- `utils/`: a set of utility (functions, objects, constants)

- `views/`: views components

The `src/` directory also contains a `main.js` file, which is the application bootstrapping script,
and the application root component: `App.vue`.
