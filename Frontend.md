## Frontend

1. [File Structure](#file-structure)
2. [Developing](#developing)
3. [Unit Tests](#unit-tests)
4. [Styling](#styling)

### File Structure
The UI app is found at `skule_vote/frontend/ui`. The app is structured as follows:
- `/assets`: helpers for styling and testing
- `/components`: every component and their respective unit tests
- `/fonts`: contains `.otf` files of our font, which we store and render on the app ourselves to ensure that Mac and Windows users see the exact same font (the OS' have different variations of Gill Sans)
- `/hooks`: all hooks used by the site and their respective unit tests
- `/images`: stores all types of media
- `/pages`: every page on the website and their respective unit tests

### Developing
Commands to start the app, run the linter, etc, can be found on the `/ui` [README](https://github.com/albogdan/skule-vote/tree/develop/skule_vote/frontend/ui) or [package.json](https://github.com/albogdan/skule-vote/blob/develop/skule_vote/frontend/ui/package.json#L25).

Once the frontend and backend developer server are running, in order QA the election site, you'll need to create a cookie to authenticate yourself, which is found at [localhost:8000/api/bypasscookie](http://localhost:8000/api/bypasscookie) (assuming the port you're using for the Django development server is 8000).

### Unit Tests

React tests are handled by [Jest](https://jestjs.io/). To run the full suite of React tests:

```bash
$ cd skule_vote/frontend/ui
$ yarn test
```

### Styling

The UI app uses [Material UI](https://material-ui.com/) for styling and components. There is no usage of CSS or SCSS as we use a mixture of Material UI's [Palette](https://material-ui.com/customization/palette/) and the library [styled-components](https://styled-components.com/). Global colors, fonts, and dark mode configuration are set using Palette in `App.js` while general component styling is done with styled-components.

To edit the globally-set colors, font-sizes, and font-families (which we don't recommend unless EngSoc has rebranded), simply edit the `createMuiTheme` object in `App.js`. The colors for `primary` and `secondary` are part of EngSoc's official colour scheme.