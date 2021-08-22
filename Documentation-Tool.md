# Documentation Tool
The Dartdoc command creates API reference documentation from Dart source code. We can add descriptions to the generated documentation by using documentation comments, which can contain markdown formatting. For guidance on writing doc comments, we have to go through the documentation part of Effective Dart.

### The links are given below:

[Documentation comments](https://dart.dev/guides/language/language-tour#documentation-comments)\
[Documentation part of Effective Dart](https://dart.dev/guides/language/effective-dart/documentation)

Run Dartdoc from the root directory of our package. For example:

![](https://github.com/sidratulmahmud/cse327_Group-4/blob/main/wiki%20images/dart.PNG)

By default, the documentation files are static HTML files, placed in the doc/API directory. To view the rendered documentation, we need an HTTP server. Although Dartdoc is in the Dart SDK, it’s also available in the Dartdoc package. We might use the package when we need a programmatic interface or when we want to try features that aren’t yet in the SDK’s version of the Dartdoc.

### The link for the Dartdoc package: [Dartdoc](https://pub.dev/packages/dartdoc)

For information on command-line options, use the --help flag:

![](https://github.com/sidratulmahmud/cse327_Group-4/blob/main/wiki%20images/dart2.PNG)