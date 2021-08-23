# Overview 


Unit test are mainly verifying the behavior of a method function or class. The test package provides the core framework for writing unit tests, and the flutter test package provides additional utilities for testing widgets.
The following method demonstrates the core features provided by the test package using the following steps:

## 1. Add the test dependency 

The test package provides the core functionality for writing tests in Dart. This is the best approach when writing packages consumed Flutter apps.

### Example :
```
dev_dependencies:
  test: <latest_version>
```


## 2. Create a test file 

We have to create two file i) counter.dart and counter_test.dart
Counter.dart this file contains a class which is help to test in the lib folder and counter_test.dart is used for the test runner when searching of tests. 

### Example:
```
counter_app/
  lib/
    counter.dart
  test/
    counter_test.dart
```


## 3. Create a class to test 
Here we have to create a counter class inside the lib/counter.dart file. It is responsible for incrementing and decrementing a value which starts from 0

### Example: 

Example: 
```
class Counter {
  int value = 0;

  void increment() => value++;

  void decrement() => value--;
}
```

## 4. Write a test for our class 
We have to write the first unit test inside the file of counter_test.dart. Here test is for defined the top-level test and we can check the results are correct by the top level expect function. This function come from the test package 

### Example:
```
import 'package:test/test.dart';
import 'package:counter_app/counter.dart';

void main() {
  test('Counter value should be incremented', () {
    final counter = Counter();

    counter.increment();

    expect(counter.value, 1);
  });
}
```

## 5. Combine multiple tests in a group 
We have several tests which are related to each other and fix them on the group function provided where the test package has.

### Example: 
```
import 'package:test/test.dart';
import 'package:counter_app/counter.dart';

void main() {
  group('Counter', () {
    test('value should start at 0', () {
      expect(Counter().value, 0);
    });

    test('value should be incremented', () {
      final counter = Counter();

      counter.increment();

      expect(counter.value, 1);
    });

    test('value should be decremented', () {
      final counter = Counter();

      counter.decrement();

      expect(counter.value, -1);
    });
  });
}
```

## 6. Run the tests
Now we have to a counter class with the tests in place for run the tests 

### Running the tests using VSCode
1. Opening the file counter_test.dart 
2. Clicking the run menu
3. Clicking the start debugging option
4.We can use the appropriate keyboard shortcut for our platform.



