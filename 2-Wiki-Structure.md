## Front Page

The Front Page is the home page of the wiki; if you have setup FitNesse as described in the [repo]().. then that will be the page that you will see when you enter http://localhost:8080 in your browser. This is because FitNesse automatically redirects to the `FrontPage`. The page is intended as the basis for Wiki navigation. You can edit the page directly by entering http://localhost:8080/FrontPage?edit. 

Example content is shown below. It shows some of the markup that you can use in test pages (we will see more of that later) and it shows how you can link to other pages in the wiki: simply by using PascalCase. For example, the word `FibonacciTest` will be replaced by a link to http://localhost:8080/FibonacciTest. You can also use more elaborate links as shown in the `To Learn More` section. There it is shown how you can link to a page somewhere in the wiki (`FitNesse.UserGuide`) while showing User Guide as the link. Finally, notice the use of the dot to denote child pages: `FitNesse.UserGuide` means the UserGuide page under the FitNesse page.

```
!1 Welcome to [[FitNesse][FitNesse.FitNesse]]!
!3 ''The fully integrated stand-alone acceptance testing framework and wiki.''

| '''A few demos'''|
| FibonacciTest |  ''A first peek at decision tables'' |
| GameManagementSuite | ''Example of more FitNesse capabilities'' |

| '''To Learn More...'''|
| [[User Guide][FitNesse.UserGuide]]|''Answer the rest of your questions here.''|
| [[Release Notes][FitNesse.ReleaseNotes]]|''Find out about FitNesse's new features''|
The normal view of the page should be like this:
```
![Front Page](images/FrontPage.png)

## Page Headers and Page Footers
In the home page screen capture in the previous chapter, you will probably have seen that there is more content than is described in the `FrontPage`: at the bottom there are some more links. That content is defined in the `PageFooter` page at http://localhost:8080/PageFooter?edit, and it will be shown on every page. Here is where you can e.g. provide quick links to facilitate navigation. The content that provides above result (one line) is:

```
[[Front Page][.FrontPage]] | [[User Guide][.FitNesse.UserGuide]] | [[root][root]] (for global 
!-!path's-!, ''etc.'') | Press '?' for keyboard shortcuts [[(edit)][.PageFooter?edit]]
```
There is also a `PageHeader` that you can use – as you may have guessed, this will provide content that shows at the top of every page, just below the logo and menu (which, by the way, are defined in the style sheets, and you normally don’t touch those unless you know exactly what you are doing). It is empty by default.

If you wish, you can create different page headers or page footers for different sections of the page hierarchy. FitNesse will first search the siblings of the current page for a PageHeader or PageFooter, then the siblings of its parent, and so on until it reaches the root. It will use the first one that it finds.

## Root Page
The `Root` Page is a special page in FitNesse. It is not the same thing as the Front Page, but it is the page that all other pages are children of. You can get to it via the URL http://localhost:8080/root. Since all pages are descendants of this page, it is a good place to store configuration data into variables, which you can then use in any page. You can also specify common `!path` declarations here.

## Page Types
FitNesse knows 3 page types: `Test`, `Suite` and `Static`. `Static` pages are pages that only contain content and no tests. A good example is the default Front Page that we showed in the previous section. 
A `Test` page is a page that contains tests. FitNesse will enable a `Test` button on a test page, allowing you to run the test(s). When you create a new page that begins or ends with `Test` or `Example`, FitNesse will automatically make it a `Test` page. The Fibonacci test that we used earlier is a good example. Notice how there is a Test button now (which the Front Page doesn’t have).

![Fibonacci Test](images/ViewFibonacciTest.png)

If you don’t use this naming convention, then you can use the Page Properties to manually configure a page as Test Page. For the FibonacciTest above, select Tools > Properties from the menu, or enter http://localhost:8080/FibonacciTest?properties. Don’t forget to save after changing.

![Page Properties](images/PageProperties.png)

`Test` Pages can use additional special pages called `SetUp` and `TearDown`. They are very useful to avoid repetition across different tests. For example, you can put the arrange activities that are the same for all tests in the `SetUp` page, so you only need to specify it once. Any common activities that are needed after all tests can be put into the `TearDown` page. The `SetUp` page will be inserted just below the Page Header, and the `TearDown` page just above the Page Footer. FitNesse searches for them in the same way as it searches for page headers and page footers. 

`Suite` Pages are useful to combine related test cases into test suites, with the ability to run all these tests at once. You can recognize a suite page by the presence of a `Suite` button. If you declare a parent site as a suite page, then it will attempt to run all its test page children recursively. Similarly to `Test` pages, if you give a new page a name beginning or ending in either `Suite` or `Examples`, then FitNesse will automatically make it a suite page.

Note that a suite only executes the test pages *under* it; e.g. test tables on a suite page will not be executed.

Special pages for suites are `SuiteSetup` and `SuiteTeardown`. You can use these to execute activities that you only need to do once for the whole suite, or activities that would considerably slow down test execution if done for each test (e.g. setting up or breaking down database connections, or opening a browser window).

Here is a quick example suite that was created under the overall suite FitSharpDemos, also showing the !contents widget, which provides a table of contents (-R2 means that it needs to show 2 levels):

![Suite Examples Menu](images/SuiteExamplesMenu.png)

The definitions per page are very simple:

Page Name|Contents
--|--
SuiteExamples|Main Suite<br/>!contents -R2
StaticPage|Static Page<br/>!contents -R2
SuitePage|Sub Suite<br/>!contents -R2
TestPage1|Test Page 1
TestPage2|Test Page 2
TestPage3|Test Page 3

![SuiteExamples](images/SuiteExamples.png)

This shows that indeed it only executes the test pages – the static and suite pages themselves are not included. Do notice that test cases under static pages and/or other suite pages *are* executed.

##	Suite Specification
We saw in the previous section that suites can be specified via the page hierarchy: all test pages under a suite page will be part of the suite. There are two other ways to specify test pages that need to be part of a suite. 

###	Cross-referencing
Sometimes you want to create suites of tests that can come from all over the wiki. A good example when that comes in handy is for creating smoke tests. To support that, you can use the cross-reference widget !see, followed by the test page name. 

To show the principle, we define a new suite page XrefSuite using test pages defined in section 6.3.3:

```
!see SuiteExamples.TestPage3
!see SuiteExamples.SuitePage.TestPage2
```
Running it should give the following result (we only show the test summaries for brevity):

![Cross Reference Suite](images/XrefSuite.png)

### Suite Queries
Another way to specify a test set in a suite is using suite queries. You can do that by defining a page as a suite, and then defining one or more suite query tables in it. 

A suite query table always starts with a row containing just `Suite`. Following that, there can be two or more rows (each with 2 columns) containing 3 types of criteria:

* `Page`: the second column is a full page name (i.e. taken from the root) – only include test pages under the specified page
* `Title`: the second column is a regular expression – only include test pages where the page title matches the regular expression
* `Content`: the second column is a regular expression – only include test pages where the content matches the regular expression.

The `Page` criterion is mandatory, and there should be at least one criterion of `Title` or `Content`. If more than one criterion is specified, the logical ‘and’ is applied, i.e. only those test cases are executed for which all the criteria apply.

If you specify multiple test queries, then the logical ‘or’ will be applied on the resulting test cases to determine which test cases are run, i.e. if a test case is returned by any of the queries, it will be executed. If it is returned more than once, it will only get executed once.

To show the querying capabilities, we also assume that `FeatureDemoSuite.ArrayTest` and  `FeatureDemoSuite.TestPage` are available. This will be the case if you followed the installation instructions.

```
Just a dummy test page containing ArrayTest
```

With that, here is an example suite query that starts from the page `FeatureDemoSuite`, and selects every test case where the title matches the regular expression TestPage[13]$ – which should match TestPage, TestPage1 and TestPage3. 
```
!|Suite                  |
|Page |FeatureDemoSuite  |
|Title|TestPage[13]{0,1}$|
```
Running it (by pressing Suite) shows that this is indeed the case:

![Suite Query Demo 1](images/SuiteQueryDemo1.png)

Here is the query that returns all pages under FitSharpDemos containing ArrayTest:
```
!|Suite               |
|Page|FeatureDemoSuite|
|Content|ArrayTest    |
```

![Suite Query Demo 2](images/SuiteQueryDemo2.png)

Now we combine the two:
```
!|Suite                  |
|Page|FeatureDemoSuite   |
|Title|TestPage[13]{0,1}$|

!|Suite               |
|Page|FeatureDemoSuite|
|Content|ArrayTest    |
```
Notice that TestPage only gets executed once, even though both queries return it:

![Suite Query Demo 2](images/SuiteQueryDemoCombined.png)

## 6.5	Variables and Symbols
FitNesse has two ways to represent an amount of text: variables and symbols. They look similar but there are distinct differences. This section will go through both, explains how to use them and how they are different.

### Variables
Variables allow you to store values that you want to use multiple times, or to make the test cases easier to read. For example, if you test an HTML page and you want to locate certain element via an XPath query, then it makes sense to store that query into a variable with a meaningful name, so you know what the query represents. Variables only exist when the page is being rendered.

You define a variable on a page using the `!define` command. Below page defines a variable named `CF_Equality` with value `-40`, and shows how to use it in a test: by using the variable name between the curly braces in `${ }`. Names can contain letters, numbers, periods and underscores. Here is an example:

```
!define CF_Equality {-40} 

!|script|TemperatureFixture                          |
|check  |convert|68 F            |to|C|20            |
|check  |convert|${CF_Equality} C|to|F|${CF_Equality}|
```

FitNesse will substitute the variable definitions during the page rendering, so in the test result you will see the substituted values and not the variable names. 

![Define and use variable](images/DefineVariableCFEquality.png)

Variable substitution is done before the test is run, so you cannot use a variable to store the result of a fixture operation. However, you can define a variable via formulas involving other variables. Formulas to be evaluated must be surrounded by ${= =}. 
Here is an example page:
```
!define TemperatureC {20}
!define TemperatureF {${=${TemperatureC} * 9/5 + 32=}}

!|script|TemperatureFixture                            |
|check  |convert|${TemperatureF} F|to|C|${TemperatureC}|
```
![Calculation With Variable](images/CalculationWithVariable.png)

The evaluation of the formula is done when it is used on the page. So, if you change the value of a variable that is used in a formula, the result will be changed as well.
Add the following to above test:
```
!define TemperatureC {25}

!|script|
|check  |convert|${TemperatureF} F|to|C|${TemperatureC}|
```
That will lead to this result:
![Calculation With Changed Variable](images/CalculationWithChangedVariable.png)

### Defining variables via the page URL
You can define or override definitions of variables in the page URL. For example, the figure below shows the result you will see if you run above test with the URL http://localhost:8080/FeatureDemoSuite.TemperatureTest?test&TemperatureC=30. Notice that even though there are definitions for the variable on the page, FitNesse only uses the value that was specified in the URL. 
![Set Variable Via URL](images/SetVariableViaUrl.png)

This feature is useful to provide FitNesse with configuration data that may differ when running the test on different environment. For example, when testing Web services, you could specify the base URL for your development, integration test, or acceptance test environments. This allows you to run the same test on different environments. The mechanism is especially useful if you kick off FitNesse tests from within automated build and deploy scripts.

### Variable Scope
As shown in the previous section, when evaluating a variable, FitNesse will first look for a definition in the URL, and then on the page itself. If it cannot find a variable definition there, it will recursively inspect the parents for a definition until it reaches the root page. If it still cannot find the definition, it will check the file [plugins.properties](../blob/master/plugins.properties) in the FitNesse data folder. Notice that this simply defines several variables:

```
Port=8080
TEST_SYSTEM=slim
slim.timeout=35
# etc.
```


We can create a page FitSharpDemos.VariableDemo to show that:
```
|Test System:            |${TEST_SYSTEM}     |
|Slim timeout:            |${slim.timeout}   |
|!-FitSharp-! home folder:|${FITSHARP_HOME}  |
|FitNesse root:           |${FITNESSE_ROOT}  |
|Command pattern:         |${COMMAND_PATTERN}|
|Test Runner:             |${TEST_RUNNER}    |
```
![Plugins Variable](images/VariableDemo.png)

The final fallback that the Wiki will try is checking if there is a Java environment variable with the name of the variable. For example, user.dir is used in Java to denote the working folder of the application. Prepend the following line to VariableDemo to show this:

```
|Working folder           |${user.dir}       |
```

![Working Folder](images/WorkingFolder.png)

This implies that you can also set variables when starting FitNesse, by using the Java –D option:

```
java -DMyJavaVariable="My Value" -jar %LOCALAPPDATA%\FitNesse\fitnesse-standalone.jar -d %LOCALAPPDATA%\FitNesse -e 0
```

After running FitNesse this way, prepend the following line to the VariableDemo page:
```
|My Java Variable         |${MyJavaVariable} |
```
![Java Variable](images/JavaVariable.png)

### Special Variables
TODO
