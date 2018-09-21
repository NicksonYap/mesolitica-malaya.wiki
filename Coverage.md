We are using ```Pytest``` to test our code and discover code tested coverages.

## How-to-test

Make sure [tests/](../tree/master/tests) inside Malaya directory,
```bash
rm -rf htmlcov && pytest --cov=malaya/ tests/ --cov-report term --cov-report html
```

After that coverage reports will be generated inside [htmlcov](../tree/master/htmlcov), you can simply open [htmlcov/index.html](../blob/master/htmlcov/index.html)

Or if you just want to check the coverage, simply open [htmlcov/index.html](../blob/master/htmlcov/index.html)

[![Coverage Status-90](https://s3.amazonaws.com/assets.coveralls.io/badges/coveralls_96.svg)](https://coveralls.io/github/DevconX/Malaya?branch=master)