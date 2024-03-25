This page give an overview of our deployment process for the form application and CDN visualisation component.

## Form

The form is a static application and since this repo is public, we decided to deploy to [GitHub pages](https://digital-land.github.io/local-plans-timetable/). When a commit is added to the `main` branch the [deploy workflow](https://github.com/digital-land/local-plans-timetable/actions/workflows/deploy.yml) is triggered and the `build-and-deploy` job is responsible for deploying the form (runs after successful test and lint). This job builds the form application (`npm run build`) and uses the [GitHub Pages Deploy Action](https://github.com/JamesIves/github-pages-deploy-action) to copy the build to the `gh-pages` branch. Pages is set to automatically redeploy for changes to `gh-pages`.

## CDN component

The CDN build uses a different Vite config (`npm run build:cdn`) to produce the JavaScript and CSS files that are distributed via CDN. Since we're using [Statically](https://statically.io/) for our CDN, we have no "bucket" to put the built files into, meaning they need to live in a branch/commit in this repo. To avoid having built files live in our `main` branch, we use the `master` branch to host the built CDN files. The deploy workflow has a `build-and-deploy-cdn` job that also uses the GitHub Pages Deploy Action to copy the build into the `master` branch. No extra configuration is needed for the CDN, the files are available at:
- https://cdn.statically.io/gh/digital-land/local-plans-timetable/master/timetable-visualisation.min.js
- https://cdn.statically.io/gh/digital-land/local-plans-timetable/master/timetable-visualisation.min.css

Note that Statically caches these changes and it takes a day for the link to the `master` branch to update (there's more detail about the caching [here](https://statically.io/docs/using-staticzap/)).

It's also important to note that because the visualisation uses GOV.UK Frontend styles, we also have to distribute the font files. The fonts are copied to `/assets/fonts` (again, in the `master` branch) and are imported in the CSS with a relative URL, e.g. `src: url(./assets/fonts/light-94a07e06a1-v2.woff2)`.