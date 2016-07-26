_[proposed and under review]_

### Concepts
- Familiarize yourself with concepts used in the rest of the library.
- React component hierarchy doesn't always mean HTML render hierarchy.
- Fix ESlint errors first. If a file is touched, please fix the ESlint errors. Sometimes special cases require an `eslint-disable` comment. Please use sparingly.
- `createClass` is preferred over ES6 classical `extend`
- Use stateless components (basically a one fat-arrow functional component) if no life-cycle methods are needed.
- Understand grandchild prop decorating such as in `MenuDropdown` and the example of creating custom trigger buttons which prevents the creation of new props such as `buttonClassName` and allows an existing component, `<Button>` to be decorated with props from its parent or grandparent while adding the flexibility of the developer to use all existing `<Button>` prop. In short, don't alias props for child components that already exist.
- Please do not use mixins. If you need an external library, import it and use it as a library, please do not add implicit dependencies, that is "invisible methods", to the `this` namespace within a component.

Preferred boolean prefixes
- is
- has
- can

### Tests



Something like [this](https://github.com/planningcenter/react-patterns#computed-props) or [this](https://github.com/krasimir/react-in-patterns) would be nice.