# Contributing to the Custom Code library

## Running the test suite
The `TestSSRSCode` project contains tests for the custom code in `SSRSCode`. It
uses the [MSTest framework](https://docs.microsoft.com/en-us/dotnet/core/testing/unit-testing-visual-basic-with-mstest#adding-more-features).

You should write tests for any new functionality you add, and ensure the test
suite passes before you deploy or push any changes to `SSRSCode`.

To run the test suite: in the Standard Toolbar, you'll see three drop-downs:
* In the first drop-down, select the `Test` configuration
* In the second drop-down, ensure `Any CPU` is selected
* In the third drop-down, ensure the project `TestSSRSCode` is selected

Then:
* Open the Test Explore with `Ctrl+E, T` (or click `Test | Test Explorer`)
* Run all tests with `Ctrl+R, V`, or click the double play button in top-left of
the Test Explorer window.

If all tests are passing, you're good to go.

## Updating the API documentation
If you've changed the API, you'll need to edit the doc-strings of the relevant
functions and update the
[API documentation](https://github.com/TheGryphonSchool/VB-for-SSRS-Reports/wiki/API-Reference).
Once you're happy with your changes,
make sure you rebuild the application to ensure the auto-generated XML
documentation is up-to-date. Running the test suite is a good way to do this.

### Have you changed the API?
The API is the collection of functions (and possibly global variables), across
any SSRSCode module, that have `Public` access modifiers in from of them.

These objects are directly accessible from SSRS reports that use them. You can
safely change their _implementations_, but if you change their names or
signatures you might break the reports that use them once you regenerate their
dependencies.

Obviously if you've changed the API, you should look in
`ReportDependencies.json` to see which reports use the modules containing the
changes, and
[update their custom code](https://github.com/TheGryphonSchool/VB-for-SSRS-Reports/wiki/Changing-the-requirements-for-an-SSRS-report),
before debugging them and re-uploading them.

### Updating the documentation
Use [vsdoc-2-md](http://varus.io/vsdoc-2-md/) to convert the XML to markdown.

* Find this file containing the API documentation in XML markdown:
`...\VB-for-SSRS-Reports\SSRSCode\bin\Release\netcoreapp3.1\SSRSCode.xml`
* Drag the file (not its contents) into the vsdoc-2-md interface
* Edit the [API reference wiki page](https://github.com/TheGryphonSchool/VB-for-SSRS-Reports/wiki/API-Reference)
and replace its contents with the new markdown.

## Using your changes in SSRS
Once you're happy with your changes, you'll want to regenerate the output files
and update the SSRS reports that need the changes. Follow 
[these instructions](https://github.com/TheGryphonSchool/VB-for-SSRS-Reports/wiki/Changing-the-requirements-for-an-SSRS-report).

You should also commit the changes and push them to this repository.