# Project Structure

Here is description of the global project structure.

## Directory Structure

The project root directory contains the following folders:

- `public/`: application static assets directory. The content of this folder will
  be copied as is in the `dist/` folder when building. Notably, this is where you
  will find the app entry point: `index.html`.

- `src/`: application sources directory. This is where the actual code of the app live.
  It is divided into several sub-directories:
  
  - `components/`: reusable components

  - `config/`: some config objects

  - `i18n/`: internationalization configuration

  - `router/`: application routing definition / configuration

  - `server/`: server interface code

  - `state/`: application state composables

  - `styles/`: globally shared styles

  - `utils/`: a set of utility (functions, objects, constants)

  - `views/`: views components

  This directory also contain a `main.js` file which is the application bootstrapping script
  and the application root component: `App.vue`.

- `tests/`: application tests directory. This directory contain all the code related to
  both unit and end-to-end tests.
