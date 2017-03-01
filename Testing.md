## Testing

To run the test suite, use:
```sh
make test
```


If you'd like to see coverage results you can use:
```sh
make test.coverage
```

Some of the tests take longer to run than others. Some of them need to create and read pdfs on the file system. These do not run local by default. But they do run during Travis builds. If you'd like to include these slower tests you can run them with:

```sh
make test.deluxe
```

To target a particular test, you can add a `SCOPE` variable. For example if I want to just test that an org user can only see applications to their own organization on the app index page, I would run:
```sh
make test \
    SCOPE=intake.tests.views.test_admin_views.TestApplicationIndex.test_that_org_user_can_only_see_apps_to_own_org
```

Alternatively you could run all the tests for the admin views with:

```sh
make test \
    SCOPE=intake.tests.views.test_admin_views
```

As you can see, the `SCOPE` variable should use the syntax of a python import path.