Package: https://github.com/Autodesk/orion-ui/tree/master/packages/react-hig

## Story Writing

* User Stories should be written as GitHub issues and attached to the appropriate development milestone. 
* Stories, bugs, and tasks should then be prioritized by the Tech Lead in this backlog: https://github.com/Autodesk/orion-ui/projects/7
* Use the https://github.com/Autodesk/orion-ui/wiki/Development-Process as a guideline for writing good stories.

## Decomposition of Stories

Every story should fall into one of the following buckets:

* [[Adapting hig.web component to React component]]

## Deployment

* Canary release is automatically deployed to npm when master build is green in circle-ci
* Official releases will need to be done manually

## Documentation

* Documentation should be written in top level README.md 
* react-storybook should be used for all code examples. See how it's being used in [react-components](https://github.com/Autodesk/orion-ui/tree/master/packages/react-components/.storybook) for inspiration

