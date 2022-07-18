## Frontend

1. [Styling](#styling)
1. [Styling](#styling)

### Developing
The UI app is found at `skule_vote/frontend/ui`. The app is structured as follows:
- `/components`: every component and their respective unit tests
- `/fonts`: contains `.otf` files of our font, which we store and render on the app ourselves to ensure that Mac and Windows users see the exact same font (the OS' have different variations of Gill Sans)
- `/hooks`: all hooks used by the site and their respective unit tests
- `/images`: stores all types of media
- `/pages`: every page on the website and their respective unit tests


https://github.com/albogdan/skule-vote/tree/develop/skule_vote/frontend/ui
Within the UI app, contains

skule_vote/frontend/ui/src/components

### Styling

The UI app uses [Material UI](https://material-ui.com/) for styling and components. There is no usage of CSS or SCSS as we use a mixture of Material UI's [Palette](https://material-ui.com/customization/palette/) and the library [styled-components](https://styled-components.com/). Global colors, fonts, and dark mode configuration are set using Palette in `App.js` while general component styling is done with styled-components.

To edit the globally-set colors, font-sizes, and font-families (which we don't recommend unless EngSoc has rebranded), simply edit the `createMuiTheme` object in `App.js`. The colors for `primary` and `secondary` are part of EngSoc's official colour scheme.