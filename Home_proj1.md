# Section A: Description

## A.1: State of System

After performing basic tests, the application appears to be fully working. Still need to perform more exhaustive testing with the main menu, but all standard tests so far pass just fine.

## A.2 List of Classes

* `Address`
  * Stores address-related information, including street address, city name, state code, and ZIP code.
* `AddressBook`
  * Stores all address entries in a single list. Allows adding new entries, removing entries (based on either last name or equity), querying and return a list of entries from the list, and reading entries from a file.
* `AddressBookApplication`
  * The main class of the project. Also contains an `#init(String)` static method for reading from a file.
* `AddressEntry`
  * Stores contact information, such as first name, last name, address (`Address`), phone number, and e-mail address.
* `Menu`
  * Contains a bunch of helper methods for usage in the terminal menu portion of this application.
* `AddressTest`
  * Test cases for the `Address` class
* `AddressBookTest`
  * Test cases for the `AddressBook` class
* `AddressEntryTest`
  * Test cases for the `AddressEntry` class

# Section B: JavaDoc Link

http://csweb01.csueastbay.edu/~zh8985/project1/docs/

# Section C: UML/Design

![UML diagram for Address Book Application](http://csweb01.csueastbay.edu/~zh8985/project1/assets/design.svg)

# Section D: Working Screenshots

## D.1: Work Instance 1

![](http://csweb01.csueastbay.edu/~zh8985/project1/screenshots/1.png)

## D.2: Work Instance 2

![](http://csweb01.csueastbay.edu/~zh8985/project1/screenshots/2.png)

## D.3: Work Instance 3

![](http://csweb01.csueastbay.edu/~zh8985/project1/screenshots/3.png)

## D.4: Work Instance 4

![](http://csweb01.csueastbay.edu/~zh8985/project1/screenshots/4.png)

# Section E: Commit History

![List of commits](http://csweb01.csueastbay.edu/~zh8985/project1/screenshots/commits.png)

![Code tree](http://csweb01.csueastbay.edu/~zh8985/project1/screenshots/codetree.png)

# Section F: Demonstrate Project

https://www.youtube.com/watch?v=y7KXG3wjMK8