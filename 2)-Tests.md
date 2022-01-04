## Documentation
* pytest package: https://docs.pytest.org/en/latest/
* how to work with fixtures: https://docs.pytest.org/en/latest/fixture.html#fixtures
* skip tests (useful while the developement): http://doc.pytest.org/en/latest/skipping.html
* run the tests for different python versions: https://pypi.org/project/tox/
* good practices: https://docs.pytest.org/en/latest/goodpractices.html#use-tox


## Useful commands
```
# run all tests
pytest

# run all tests from test_foo.py module
pytest tests/test_foo.py

# run a specific test from the test_foo.py module
pytest tests/test_foo.py::TestBar::test_foo_bar.py

# print test executing times
pytest --durations=0

# print stdout in tests (disable all capturing)
pytest -s

# skip test by adding decorator in the test definition
@pytest.mark.skip(reason="no way of currently testing this")
test_foo
```