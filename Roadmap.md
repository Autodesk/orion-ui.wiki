Orion is an HTML component library meant to work with any front-end framework. React, Angular 1.x, Angular 2.x or Vanilla JS. The goal is to provide a 'native' experience to any of the supported frameworks. To do that we write components using the Web Components APIs and then wrap them in adapters. The next three months is proving out this concept with some production grade components. 

By focusing on Web Components and building adapters for other languages we strive to keep the overall size of the Orion UI library small avoiding the need for another runtime. Also by providing rich controls and components which work in both Angular and React we can offer a consistent experience to companies that have web applications which are built in various front-end technologies.

## Deep Narrow Slice Controls

These controls are not part of Bootstrap or any of the popular UI frameworks, they are composed of many other small components and most web applications do not want to write these components themselves, they'll use something like [react-select](https://github.com/JedWatson/react-select) or [react-dates](https://github.com/airbnb/react-dates). We're going to re-build both of these components but make them work just as well in React, but also in any other front-end framework.

* [ ] Select Menu
* [ ] Date Picker

## Set up the machine

Since this project is new we'll need to get all the various systems up and running so that we can release smoothly. This includes CI/CD, Test Automation, and release management.

* [ ] Visual Regression Testing
* [x] Unit Testing on Pull Request
* [ ] Snapshot Builds on Pull Request
* [ ] Pre-release publish to npm
* [ ] Automated Code Quality & Linting

## API Documentation

One of the expectation of component libraries is good documentation. We'll need to be able to preview the components, their various states, and see how easy it is to integrate them into our applications.

* [ ] Component Listing w Description & Props
* [ ] Source Code Samples
* [ ] First Sample Application: Web App

##