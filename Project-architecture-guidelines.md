This is out of date. Please refer to [CONTRIBUTING.md](https://github.com/salesforce-ux/design-system-react/blob/master/CONTRIBUTING.md)

_[proposed and under review]_

### Concepts and Best Practices
- This library should include only components which have approved patterns in SLDS.
- Familiarize yourself with concepts used in the rest of the library.
- If a file is touched that has outstanding ESlint errors, please fix the ESlint errors first (and in a separate commit). Sometimes special cases require an `eslint-disable` comment for a particular rule and/or line. Please use sparingly.
- `React.createClass` is preferred over ES6 classes and `extend` at this time.
- Prefer stateless components (basically a one fat-arrow functional component) unless you need state. Try not to use state.
- Avoid mixins. Instead, import and use shared code and external libraries as libraries, or use higher-order components. Do not add external dependencies unless absolutely necessary. Consider the "total cost of ownership" of all dependencies.
- Be careful with [rest operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters) when passively applying unnamed and unknown props to JSX nodes. This concept allows flexibility to the consuming developer, but is difficult to track for maintainers. If rest operators should be used, be sure to deconstruct each one that is actually needed by the JSX nodes, so that the rest operator only handles "unknown props." In short, don't utilize any properties in the `...props` object within the component. After using `const { active, className, ...other } = props;` do not go back to using this.prop.* anywhere in the render function.
- Use the controlled/uncontrolled callback/prop pattern. By default, React components should be "controlled" - exposing a callback and expecting their parent to control them. If a component needs to ability to also manage its own state (be an "uncontrolled" component) in particular situations the parent should still be able to take over and make it controlled simply by passing in a value for the prop. For instance, an `onModalClose` callback could change `isModalOpen` to `false` when it is ready to close the modal. For more detail and examples of this pattern, visit [DIMOC: Do It Myself or Callback](https://gist.github.com/jamesgpearce/53a6fc57677870f93248).
- Event callbacks should pass in the synthetic event, then a data object with contents that relate to the event.
- If a prop is a boolean, please prefix with `is` or `can` or suffix it with `-able`. Never default a prop to `true`.
- Add as many prop checking tests that will _only run in development_ as needed via `checkProp`. If the test can become an independent module and work in multiple components, add it to the `utilities` folder.
- Any text the user can read (including a11y text for screenreaders) should be able to be set via a prop for internationalization.
- React component hierarchy doesn't always mean HTML tag hierarchy. Sometimes children become the wrapping component.
- Understand grandchild prop decorating such as in `MenuDropdown` and the example of creating custom trigger buttons which prevents the creation of new props such as `buttonClassName` and allows an existing component, `<Button>` to be decorated with props from its parent or grandparent while adding the flexibility of the developer to use all existing `<Button>` props. In short, don't alias props for child components that already exist.
- [Props in getInitialState is an anti-pattern.](https://facebook.github.io/react/tips/props-in-getInitialState-as-anti-pattern.html)
- Read [JSX Gotchas](https://facebook.github.io/react/docs/jsx-gotchas.html#html-entities)

## Component Organization

* `createClass`
  * display name
  * prop types
  * defaults and initial state
  * life cycle methods
  * sub-render methods
  * primary render

```javascript
const AppLauncherSection = React.createClass({
  displayName: EXTERNAL_CONSTANT,
  propTypes: {
    /**
     * The title for this section of apps.
     */
    title: PropTypes.string.isRequired
  },

  getDefaultProps () {
    return {
      collapseSectionAssistiveText: 'Toggle visibility of section'
    };
  },

  getInitialState () {
    return {
      isOpen: true
    };
  },

  toggleOpen (event) {
    this.setState({ isOpen: !this.state.isOpen });

    if (isFunction(this.props.onToggleClick)) {
      this.props.onToggleClick(event);
    }
  },

  // render should be last
  render () {
    const isOpen = this.props.isOpen !== undefined ? this.props.isOpen : this.state.isOpen;
    const iconIsOpenClass = isOpen ? 'slds-is-open' : 'slds-is-close';
    const sectionIsOpenClass = isOpen ? 'slds-is-expanded' : 'slds-is-collapsed';

    return (
      <div className={classNames('slds-section', iconIsOpenClass)}>
        <div className="slds-section__title">

          {this.props.hasToggle || this.props.onToggleClick
            ? <Button
              assistiveText={this.props.collapseSectionAssistiveText}
              iconName="switch"
              onClick={this.toggleOpen}
              className="slds-button--icon slds-m-right--small slds-is-open"
              variant="icon"
            />
            : null
          }
          <h3>{this.props.title}</h3>
        </div>
        <div className="slds-section__content">
          <ul className={classNames('slds-grid slds-grid--pull-padded slds-wrap', sectionIsOpenClass)}>
            {React.Children.map(this.props.children, (child) => (
              <li
                className={classNames(
                  'slds-col--padded slds-grow-none',
                  child.props.size === 'small'
                  ? 'slds-size--xx-small'
                  : 'slds-size--1-of-1 slds-medium-size--1-of-3'
                )}
              >
                {child}
              </li>
            ))}
          </ul>
        </div>
      </div>
    );
  }
});
```

## Formatting Props

Wrap props on newlines for exactly 2 or more. Always list alphabetically.

```html
// bad
<Person
 firstName="Michael" />

// good
<Person firstName="Michael" />
```

```html
// bad
<Person firstName="Michael" lastName="Chan" occupation="Designer" favoriteFood="Drunken Noodles" />

// good
<Person
 favoriteFood="Drunken Noodles"
 firstName="Michael"
 lastName="Chan"
 occupation="Designer" />
```

## Prefer Ternary to Sub-render

Keep login inside the `render`.

```javascript
// bad
renderSmilingStatement () {
  return <strong>{(this.state.isSmiling) ? " is smiling." : ""}</strong>;
},

render () {
  return <div>{this.props.name}{this.renderSmilingStatement()}</div>;
}
```

```javascript
// good
render () {
  return (
    <div>
      {this.props.name}
      {(this.state.smiling)
        ? <span>is smiling</span>
        : null
      }
    </div>
  );
}
```

## Naming Handler Methods

Name the handler methods after their triggering event.

```javascript
// bad
punchABadger () { /*...*/ },

render () {
  return <div onClick={this.punchABadger} />;
}
```

```javascript
// good
handleClick () { /*...*/ },

render () {
  return <div onClick={this.handleClick} />;
}
```

Handler names should:

- begin with `handle`
- end with the name of the event they handle (eg, `Click`, `Change`)
- be present-tense

If you need to disambiguate handlers, add additional information between
`handle` and the event name. For example, you can distinguish between `onChange`
handlers: `handleNameChange` and `handleAgeChange`. When you do this, ask
yourself if you should be creating a new component.

## classnames

Use [classNames](https://www.npmjs.com/package/classnames) to manage conditional classes.

```javascript
// bad
get classes () {
  let classes = ['MyComponent'];

  if (this.state.active) {
    classes.push('MyComponent--active');
  }

  return classes.join(' ');
}

render () {
  return <div className={this.classes} />;
}
```

```javascript
// good
render () {
  let classes = {
    'MyComponent': true,
    'MyComponent--active': this.state.active
  };

  return <div className={classnames(classes)} />;
}
```

Read: [Class Name Manipulation](https://github.com/JedWatson/classnames/blob/master/README.md)

from the [Planning Center](https://github.com/planningcenter/react-patterns)

### Unit Tests
_[coming soon]_

Something like [this](https://github.com/planningcenter/react-patterns#computed-props) or [this](https://github.com/krasimir/react-in-patterns) would be nice.