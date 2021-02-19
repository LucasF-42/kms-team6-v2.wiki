# Testing & Deployment

## Continuous Deployment

This project uses TRAVIS CI for continuous integration/deployment, as well as Hound CI for linting.

## Testing

TRAVIS CI is configured to run the available tests specified under `npm test` on each deploy. These currently include unit tests using the 'Mocha' framework, as well as E2E tests using the 'Cypress.io' framework.  

## Deployment

TRAVIS CI is also set up to automatically deploy the most recent version of the master branch on Github-pages. The most recent version can be visited [here](https://lucasf-42.github.io/kms-team6-v2/).
