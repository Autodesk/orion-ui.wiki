## interface.json

Start by examining the hig.web [interface.json](https://github.com/adsk-hig/hig.web/blob/ce1abb8b8977e24ee393593df4feb480164bb42c/src/interface/interface.json#L37) and find the component you want to convert.

There are three sub-sections to every component:

1. `"methods"`

Methods have two jobs. They either change the view state of the component or they set up an event listener. Event listeners are identified by having the value of `HIG.abstract.EventObject`. As far as React is concerned methods and events need to be adapted to properties but the way we adapt them is slightly different.

2. `"partials"`

Partials are sub-components which can only exist in the context of the parent component. They are identical in all other respects. Construction of a partial is done via an instance of the parent. [See example](https://github.com/adsk-hig/hig.web/blob/ce1abb8b8977e24ee393593df4feb480164bb42c/src/web/components/global-nav/tests/tests-global-nav.html#L19). When adapting to React partials generally become child React Components. The [React Context](https://facebook.github.io/react/docs/context) API is [used to connect child nodes to their parents](https://github.com/Autodesk/orion-ui/blob/dd3d53c2d0e59c4c6668943dfe67517794308154/packages/react-hig/src/react-hig.js#L32) to construct hig.web instances. 

3. defaults

Defaults are properties of a component which can be specified in the constructor function. The rule of thumb is to use the defaults as the React Component property names. 

## React Component API

* Adapting a hig.web component to React roughly follows the following equation: `defaults + events + children`

To illustrate I'll use the [GlobalNav](https://github.com/adsk-hig/hig.web/blob/ce1abb8b8977e24ee393593df4feb480164bb42c/src/interface/interface.json#L13) API. 

* Decide the JSX Element name: `Button`
* Start with empty props:

```typescript
interface Props {}
```

* Add the defaults:

```typescript
interface Props {
  title: string;
  link: string;
}
```

* Add the events (methods with value of `HIG.abstract.EventObject`)