# react-themed
A flexible library for styling React components. Intended for projects using global CSS, [JSS](https://github.com/cssinjs/jss), [CSS Modules](https://github.com/css-modules/css-modules), or any other [CSS in JS](https://github.com/MicheleBertoli/css-in-js) based library that compiles CSS classname reference objects.

## Features
- A [higher-order](https://facebook.github.io/react/docs/higher-order-components.html) React component for injecting styles.
- A [provider](https://medium.com/@bloodyowl/the-provider-and-higher-order-component-patterns-with-react-d16ab2d1636) component for context themes.
- Tools for 
## Documentation
- [Features](#features)
- [Installation](#installation)
- [Terminology](#terminology)
- [Basic Usage](#basic-usage)
- [Theme Composition](#theme-composition)
- [Context Themes](#context-themes)
- [API Reference](#api)


### Installation
Install the stable version:
```bash
$ npm i --save react-themed
```

### Terminology
This documentation makes use of the following terminology:
- `theme` - A plain object containing classname references used by one or more React components.
- `theme composition` - The combination of two or more themes, where overlapping re concatenating classnames, thereby 

### Basic Usage
`react-themed` provides a [higher-order component](https://facebook.github.io/react/docs/higher-order-components.html) for wrapping your React components, using either a ES7 decorator, or a currying function.

#### Using wrapping function
```javascript
import themed from 'react-themed'
import styles from './Button.css'

const Button = ({ theme, ...props }) => (
  <button {...props} className={theme.button} />
)

export default themed(styles)(Button)
```

#### Using ES7 decorator
```javascript
import themed from 'react-themed'
import styles from './Button.css'

@themed(styles)

export default ({ theme, ...props }) => (
  <button {...props} className={theme.button} />
)
```

#### Configure the component
```javascript
import themed from 'react-themed'
import styles from './Button.css'

@themed(styles, {
  pure: true,
  propName: 'classes',
})

export default ({ theme, ...props }) => (
  <button {...props} className={theme.button} />
)
```

## Theme Composition

#### Chain themed components
```javascript
import themed from 'react-themed'
import styles from './Button.css'

const Button = ({ theme, ...props }) => (
  <button {...props} className={theme.button} />
)

const Default = themed({
  button: styles.button,
})(Button)

const Primary = themed({
  button: styles.primary,
})(Default)
```

#### Append theme during render
```javascript
import themed from 'react-themed'
import Button from './Button'
import styles from './Form.css'

export default props => (
  <form className={styles.form}>
    <Button theme={{ button: styles.button }}>Submit</Button>
  </form>
)
```

#### Customize theme composition
```javascript
import themed from 'react-themed'
import styles from './Button.css'
import custom from './Custom.css'

const Button = ({ theme, ...props }) => (
  <button {...props} className={theme.button} />
)

const Default = themed({
  button: styles.button,
})(Button)

const Primary = themed(prev => ({
  ...prev,
  ...custom,
}))(Default)
```

## Context Themes
This library currently supports two context theme shapes.

```javascript
// Flat
const theme = {
  Button: 'button',
  Button_primary: 'button-primary'
}

// Nested
const theme = {
  Button: {
    button: 'button',
    primary: 'button-primary',
  },
}
```

#### Activate a context theme
```javascript
import { ThemeProvider } from 'react-themed'

const App = props => (
  <ThemeProvider theme={props.theme} />
    {props.children}
  </ThemeProvider>
)
```

#### Use a context theme (flat)
```javascript
import themed from 'react-themed'

// select classnames
@themed([
  'Button',
  'Button_primary',
])

export default ({ theme, ...props }) => (
  <button {...props} className={theme.Button} />
)
```

#### Use a context theme (nested)
```javascript
import themed from 'react-themed'

// select theme name
@themed('Button')

export default ({ theme, ...props }) => (
  <button {...props} className={theme.button} />
)
```

#### Customize context theme composition
```javascript
import themed from 'react-themed'
import styles from './Custom.css'

@themed((prev, ctx) => ({
  ...ctx.Button,
  ...styles,
}))

export default ({ theme, ...props }) => (
  <button {...props} className={theme.button} />
)
```

## API
### `<ThemeProvider theme [compose]>`
Adds a theme to the context of a component tree, making it available to `themed()` calls.
- [`theme`] \(*Object*): The theme object.
- [`compose`] \(*Bool*): Specifies that the provided theme should be composed with any themes already added to the context via separate `ThemeProvider` components higher up the tree.

### `themed([theme], [options])`
Creates a new [HOC](https://facebook.github.io/react/docs/higher-order-components.html) that returns a `Themed` component.
- [`theme|identifier|selector(prev, context):theme`] \(*Object|String|Array|Function*): The theme to assign to the component.  Can be either a plain object, a string/array for selecting a context theme, or a function that receives a previously assigned theme and context theme as arguments, and returns a plain object.
- [`options`] \(*Object*): Configures the default options for the `Themed` component.
  - [`propName`] \(*String*): The name of the prop the theme gets assigned to, defaults to `theme`.
  - [`pure`] \(*Bool*): Indicates the component should inherit from `PureComponent`.
  - [`compose`] \(*Func*): Specifies default merging function to use when composing multiple themes.
  - [`mergeProps(ownProps, themeProps): props`] \(*Function*): If specified, it is passed the parent props and an object containing the theme prop. The returned plain object is passed as props to the wrapped component.

### `<Themed [theme] [themeConfig]>`
The *themed* component that gets created by the `themed` decorator.
- [`theme`] \(*Object|String|Array|Function*): A custom theme.  

### `compose(target, ...themes)`
Recursively merges theme objects by concatenating string values for overlapping keys.

## License
MIT
