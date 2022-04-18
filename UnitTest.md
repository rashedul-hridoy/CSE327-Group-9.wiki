# Overview

The unittest unit testing framework was originally inspired by JUnit and has a similar flavor as major unit testing frameworks in other languages. It supports test automation, sharing of setup and shutdown code for tests, aggregation of tests into collections, and independence of the tests from the reporting framework.

To achieve this, unittest supports some important concepts in an object-oriented way:
Test fixture

A test fixture represents the preparation needed to perform one or more tests, and any associated cleanup actions. This may involve, for example, creating temporary or proxy databases, directories, or starting a server process.
Test case

A test case is the individual unit of testing. It checks for a specific response to a particular set of inputs. unittest provides a base class, TestCase, which may be used to create new test cases.
Test suite

A test suite is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.
Test runner

A test runner is a component that orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.

# Example:
![Screenshot from 2022-04-18 02-16-32](https://user-images.githubusercontent.com/85054248/163848810-ab22fdee-26df-4e11-9356-038ac8d5b465.png)

![Screenshot from 2022-04-18 02-12-04](https://user-images.githubusercontent.com/85054248/163848819-b5a10bad-ec57-4451-b272-242fc75d9571.png)
