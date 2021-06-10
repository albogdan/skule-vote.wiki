## Unit Testing
* [Django](#django)
* [React](#react)

### Django

Django unit tests are handled by Django through Python's unittest framework. To run the full suite of Django unit tests run:

```bash
$ cd skule-vote/
$ python manage.py test
```
To run a particular test, append to the previous command the location of the test as follows: `<app_name>.<test_file>.<TestClass>.<test_method>`. For example:

```bash
$ cd skule-vote/
$ python manage.py test backend.tests.CookieViewTestCase.test_get_cookie
```



### React

React tests are handled by [Jest](https://jestjs.io/). To run the full suite of React tests:

```bash
$ cd skule-vote/frontend/ui/
$ yarn test
```