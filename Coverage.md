# Malaya Coverage

We are using ```Pytest``` to test our code and discover code tested coverages.

## How-to-test

Make sure ```tests/``` inside Malaya directory,
```bash
rm -rf htmlcov && pytest --cov=malaya/ tests/ --cov-report term --cov-report html
```

After that coverage reports will be generated inside ```htmlcov```, you can simply open ```htmlcov/index.html```

Or if you just want to check the coverage, simply open ```htmlcov/index.html```

