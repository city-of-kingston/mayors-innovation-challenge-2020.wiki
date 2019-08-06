This site is built using React, NextJS, and Travis CI for automated builds. This means that the site will be rebuilt and published whenever a commit is made on the `master` branch.

## Development
To locally work on developing this site, first clone the repo locally and run the following commands to start a NextJS development server:
```
npm i
npm run dev
```

That's it! There are a few other npm scripts configured as well:

`npm run build`: Triggers NextJS to build the site into static files.  
`npm run export`: Will copy the built NextJS site to the `out/` directory.  
`npm start`: Starts a static file server using NextJS, requires the build command to have been run to generate the pages.

## Building
This site is set up to automatically build and deploy to GitHub pages when a commit is made on the master branch. This is accomplished using Travis CI, and configured by the `.travis.yml` file in the root of the repo. Travis automatically runs the `build` and `export` scripts, then it pushes the contents of the generated `out/` directory to the `gh-pages` branch of this repo, which gets served as the website.

### Skipping Auto-Build
To have Travis CI ignore a commit made to the `master` branch (e.g. when changing the README), simply put `[ci skip]` in the commit message.