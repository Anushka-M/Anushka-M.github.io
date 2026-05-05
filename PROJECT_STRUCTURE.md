# Portfolio Project Structure

## Overview
This React portfolio project follows the structure of a professional portfolio website with organized assets, components, and styles.

## Project Structure

```
src/
├── assets/
│   ├── fonts/          # Custom fonts (place .ttf, .woff, .woff2 files here)
│   └── images/         # Images, logos, etc.
├── components/
│   ├── _variables.scss # SCSS variables and mixins
│   ├── Home/
│   │   ├── index.js    # Home component
│   │   └── Home.scss   # Home component styles
│   └── ...             # Other components
├── App.js              # Main App component
├── App.scss            # App styles (primary color: green #22c55e)
├── main.js             # Entry point
├── index.css           # Global styles
└── globals.css         # (legacy - now using index.css)
```

## Key Features

- **Primary Color**: Green (#22c55e)
- **Secondary Color**: Dark green (#1ea853)
- **Font**: Roboto (from Google Fonts)
- **Animations**: animate.css included
- **Loaders**: loaders.css included
- **Styling**: Sass/SCSS for modular styles

## Adding New Components

1. Create a folder in `src/components/ComponentName/`
2. Add `index.js` and `ComponentName.scss`
3. Import variables from `_variables.scss`
4. Use the defined colors and styles

Example:
```scss
// In components/ComponentName/ComponentName.scss
@import '../_variables.scss';

.component-class {
  color: $primary-color;
}
```

## Adding Custom Fonts

1. Place font files in `src/assets/fonts/`
2. Define @font-face in `App.scss`
3. Use in your components

## Responsive Design

Breakpoints are defined in `App.scss`:
- Tablet: 768px
- Desktop: 1200px
