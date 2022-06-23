## What is Mealplanr
[`apps/mealplanr-api`](https://github.com/BHelpful/BHelpful/tree/master/apps/mealplanr-api) is the backend part of the Mealplanr package. The backend is just a API that the frontend hooks into.

## Prerequisites
- [MongoDB](https://www.mongodb.com/try/download/community?tck=docs_server&_ga=2.195702308.908449338.1643874552-2052771254.1635780830)
- Node (min. version `17.4.0`) (Read the link to install MongoDB for guide to install Node)
  - [Yarn package manager](https://yarnpkg.com/getting-started/install)

## Installation
* Install or update packages by using `yarn` or `yarn install` in the console (takes a hot minute first time).
* Generate environment file (.env) with `yarn gen:env`
* Start the mealplanr package with `yarn start:mp`

_If you cannot update packages try removing `node_modules` and/or `yarn.lock`, and rerun `yarn`._

## Info and Features
* Default address to access the API is: http://localhost:3333/
* API documentation can be found at [http://localhost:3333/api-docs/](http://localhost:3333/api-docs/), when application is running properly.