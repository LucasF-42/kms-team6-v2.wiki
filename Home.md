# IOKE Wiki

## CI/CD

This project uses [Travis CI](https://travis-ci.com/github/LucasF-42/kms-team6-v2) for continuous integration/deployment, as well as Hound CI for linting. Builds by Travis CI will fail if any provided test in the projects test suite fails. Hound is configured to use `jshint` as a linting tool.  
Both tools run for each Pull-Request and Push on this project.

### Testing

Travis CI is configured to run the available tests specified under `npm test` on each deploy. These currently include unit tests using the Mocha framework, as well as E2E tests using the Cypress framework.

The unit tests can be found in `./tests/test.js`, the E2E-tests in `./cypress/integration/e2e_tests.js`.

### Deployment

Travis CI is also set up to automatically deploy the most recent version of the master branch on Github-pages. The most recent version can be visited [here](https://lucasf-42.github.io/kms-team6-v2/).
