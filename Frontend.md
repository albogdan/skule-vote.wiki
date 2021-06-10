## Frontend

1. [Styling](#styling)
2. [Media Queries and Responsiveness](#media-queries-and-responsiveness)

### Styling

The UI app uses [Material UI](https://material-ui.com/) for styling and components. There is no usage of CSS or SCSS as we use a mixture of Material UI's [Palette](https://material-ui.com/customization/palette/) and the library [styled-components](https://styled-components.com/). Global colors, fonts, and dark mode configuration are set using Palette in `App.js` while general component styling is done with styled-components.

To edit the globally-set colors, font-sizes, and font-families (which we don't recommend unless EngSoc has rebranded), simply edit the `createMuiTheme` object in `App.js`. The colors for `primary` and `secondary` are part of EngSoc's official colour scheme.

#### Media Queries and Responsiveness

Predetermined breakpoints are set in `assets/breakpoints.js`. These values correspond to Material UI's breakpoints in their components. Do not change these predetermined values as it will cause inconsistency with breakpoints in Material UI which are out of our control.

To use the breakpoints, instead of...

```bash
const Wrapper = styled.div`
  padding: 20px 15px;
  @media (max-width: 600px) {
    padding: 16px 12px;
  }
`;
```

...import `responsive` from `breakpoints.js` and use like...

```bash
const Wrapper = styled.div`
  padding: 20px 15px;
  @media ${responsive.smDown} {
    padding: 16px 12px;
  }
`;
```