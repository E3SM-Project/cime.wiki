# Testing
Before making a Pull Request to the ESCMI/CIME github, test your changes:

## Python
### Required
cd to utils/python/tests
> ./scripts_regression_tests --fast   (skips building/running X and A case tests).

### Recommended
1. Run "pylint --disable C" on any modified python files.

2. Cd to cime/scripts
   ./create_test cime_developer   (runs the X and A case tests)



