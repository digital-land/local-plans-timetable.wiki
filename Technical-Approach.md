**Note:** This page details initial thoughts/discussions for our approach, not all of these ideas have been kept during development

This work follows from the timetable alpha: https://github.com/digital-land/plan-making

## Framework and build

We'll build the components in this library using [React](https://react.dev/) (deviating from the usage of `Preact` in the alpha) and build with [Vite](https://vitejs.dev/). We've chosen standard tools to ensure the ease of long term maintainability of these components.

## Deployment/distribution

### Hosting

As with the alpha, we'll use [Storybook](https://storybook.js.org/) to display the components we're building, with separate stories for the form and visualisation components. As the visualisation component is intended to be consumed by LPAs, this can also act as an example of the component (separate work will provide a guide for how to setup and use the visualisation, which will eventually be hosted on [Local Plans Home (LPH)](https://github.com/digital-land/local-plans-home). ~We'll be deploying the Storybook to GitHub Pages for visibility and this will be the initial home for the timetable form before it can be hosted in LPH (eventually we may decide to move the form into the LPH repo).~ The form will not be hosted on LPH as this content will be on Whitehall, we'll deploy the form to Pages instead of the Storybook.

### CDN

The visualisation component will be deployed via [Statically](https://statically.io/) (see [here](https://github.com/digital-land/plan-making/wiki/CDN-Investigation) for the original investigation). The initial plan for versioning for the CDN component is to drive a "latest" version from the main branch (potentially via a `latest` tag) and use specific versioned tags for stable releases (we may consider [Semantic Versioning](https://semver.org/)).

### Publishing

If we decide not to move the form into the LPH repo, another option for us is to publish the component to [npm](https://www.npmjs.com/). If we decide to go for this approach, it may make sense to also publish the visualisation component to give more flexibility to LPAs.

## GDS Components

We'll be using [GOV.UK Frontend](https://frontend.design-system.service.gov.uk/) for styling. As we're not using Nunjucks (so we can't use the macros), we'll use the [HTML snippets](https://design-system.service.gov.uk/components/) to create React components as needed.

## Misc considerations

- The alpha provided JSON output from the form, we'll be using CSV
- In the interest of using standard tools, we may use [yup](https://github.com/jquense/yup) for form validation

## Testing

We'll be writing unit tests with [Jest](https://jestjs.io/) and [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) that will run against all PRs (and main) alongside a lint step.