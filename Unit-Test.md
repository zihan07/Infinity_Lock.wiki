# Unit test - Unit Testing Framework

[unittest — Unit testing framework](https://github.com/Abrar-Sultan/covid-19_help_service_application/wiki/Unit-Test#unittest--unit-testing-framework)
[Python Unit Test Module](https://docs.python.org/3/library/unittest.html)

[Overview](https://github.com/Abrar-Sultan/covid-19_help_service_application/wiki/Unit-Test#overview)
The unittest unit testing framework was originally inspired by JUnit and has a similar flavor as major unit testing frameworks in other languages. It supports test automation, sharing of setup and shutdown code for tests, aggregation of tests into collections, and independence of the tests from the reporting framework.

To achieve this, unittest supports some important concepts in an object-oriented way:

[Test fixture](https://github.com/Abrar-Sultan/covid-19_help_service_application/wiki/Unit-Test#test-fixture)
A test fixture represents the preparation needed to perform one or more tests, and any associated cleanup actions. This may involve, for example, creating temporary or proxy databases, directories, or starting a server process.

[Test case](https://github.com/Abrar-Sultan/covid-19_help_service_application/wiki/Unit-Test#test-case)
A test case is the individual unit of testing. It checks for a specific response to a particular set of inputs. unittest provides a base class, TestCase, which may be used to create new test cases.

[Test suite](https://github.com/Abrar-Sultan/covid-19_help_service_application/wiki/Unit-Test#test-suite)
A test suite is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.

[Test runner](https://github.com/Abrar-Sultan/covid-19_help_service_application/wiki/Unit-Test#test-runner)
A test runner is a component which orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.

[Basic Example](https://github.com/Abrar-Sultan/covid-19_help_service_application/wiki/Unit-Test#basic-example)
The unittest module provides a rich set of tools for constructing and running tests. This section demonstrates that a small subset of the tools suffices to meet the needs of most users.

Here is a short script to test three-string methods:

import unittest

class TestStringMethods(unittest.TestCase):

    def test_upper(self):
        self.assertEqual('foo'.upper(), 'FOO')

    def test_isupper(self):
        self.assertTrue('FOO'.isupper())
        self.assertFalse('Foo'.isupper())

    def test_split(self):
        s = 'hello world'
        self.assertEqual(s.split(), ['hello', 'world'])
        # check that s.split fails when the separator is not a string
        with self.assertRaises(TypeError):
            s.split(2)

if __name__ == '__main__':
    unittest.main()
[Usage](https://github.com/Abrar-Sultan/covid-19_help_service_application/wiki/Unit-Test#usage)
Import unittest
Test name must start with test_
From terminal run command: python file_name.py
[Testing these methods:](https://github.com/Abrar-Sultan/covid-19_help_service_application/wiki/Unit-Test#testing-these-methods)
def add(x, y):
    return x + y


def subtract(x, y):
    return x - y


def multiply(x, y):
    return x * y


def divide(x, y):
    if y == 0:
        raise ValueError('Can not divide by zero!')
    return x / y

[Test Class](https://github.com/Abrar-Sultan/covid-19_help_service_application/wiki/Unit-Test#test-class)
import unittest
import calc


class TestCalc(unittest.TestCase):

    def test_add(self):
        self.assertEqual(calc.add(10, 20), 30)
        self.assertEqual(calc.add(-5, 15), 10)

    def test_subtract(self):
        self.assertEqual(calc.subtract(50, 30), 20)
        self.assertEqual(calc.subtract(5, 15), -10)

    def test_multiply(self):
        self.assertEqual(calc.multiply(10, 20), 200)
        self.assertEqual(calc.multiply(3, -9), -27)

    def test_divide(self):
        self.assertEqual(calc.divide(50, 10), 5)
        self.assertEqual(calc.divide(28, 4), 7)


if __name__ == '__main__':
    unittest.main()