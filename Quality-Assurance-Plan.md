# Quality Assurance
We will be implementing code reviews and code conventions during our development process in order to ensure quality is maintained and bugs are minimized.

## Modern Code Review

In order to maintain the quality of our product throughout its development we will loosely following the modern code review technique. For sprint/deliverable 2, the roles are as followed, based on who wrote the business methods that are the subject of review.

Team Member | Role 
------------ | ------------- 
Mairead Maloney | Author/Reviewer |
Melis Malki | Author/Reviewer |
Onur Çaycı | Integrator/Reviewer |
Murat Polat | Author/Reviewer | 
Sani Haseeb | Reviewer | 

Due to time constraints during this sprint, we did not document the review process. Instead, we statically analyzed the code, correcting conventions and identifying method problems as we saw them in order to make the tests pass. For the next sprint we will build on this technique, documenting all decision.

## Coding Conventions
The following is a list of simple coding conventions all team members will be asked to follow. Discrepancies from these conventions will be identified and corrected during code review.

* All methods and classes will follow Javadocs documentation
* All code will follow the following indentation convention commonly know as PEAR style (follow source link for more info)

(Source: http://pear.php.net/manual/en/standards.php)
* Code will be categorized in blocks by functionality, with comments heading each block rather than too many comments throughout the code
* Deep nesting of statements will be avoided
* Directory structure prescribed by clients will be provided

# Testing

## Unit Test Approaches

To write our unit tests, we will follow these principles:

* Easy to write
* Readable (easy to understand case being tested through the code)
* Reliable (only fail if there is a bug)
* Fast 
* Truly unit, not integration (integration tests covered separately)

(Source: https://www.toptal.com/qa/how-to-write-testable-code-and-why-it-matters)

## Writing Tests

With a better understanding of our testing approach and coverage criteria, the following test writing procedure will be followed:

1. Write the tests, following principles mentioned above
2. Run the tests, recording the percentage of coverage
3. If less than 75%, rewrite tests until 75% success minimum is obtained
4. Run tests, note which pass which fail
5. For failures, inspect tests to make sure cause of failure is indeed a bug, not a test error
6. Modify methods to pass tests

We will have tables measuring the coverage of the tests, by iteration. Additionally, every time we run the test suite we will have a table where we enter the tests passed and failed for that run.

## Test Coverage Criteria
The following basic criteria will be manually measured for each unit test:

* Statement coverage – Has each statement in the program been executed?
* Branch coverage – Has each branch (also called DD-path) of each control structure (such as in if and case 
  statements) been executed? For example, given an if statement, have both the true and false branches been 
  executed?
* Have all paths been executed?

## Measuring Coverage EclEmma

Using EclEmma we will determine whether or not the full branch of code is covered by the test, addressing the coverage criteria from the list above. If the full branch of code is covered, the test suite is accepted as valid. The EclEmma plugin with JaCoCo indicates in green highlighter the code that was covered by the test. Therefore, we can establish approximate percentages of what how much code is covered. We want to optimize this value, so we may rewrite our tests several times

(Source: https://en.wikipedia.org/wiki/Code_coverage)

## RESTful Service Tests
We will be using be testing the integration of our RESTful services Advanced Rest Client. We are choosing this Rest Client because we were provided specific instructions for it. In addition, it is ranked one of the best and used by over 1 million people. 

Source: (https://www.techbeamers.com/3-must-have-chrome-rest-clients-for-api-testing/#a-quick-comparison-of-chrome-rest-clients)

To test, we will go through each RESTful service and make sure a 200 response code is sent from the http request.

Further integration tests will not be performed at this time as there is inadequate instructions to do so.




 



