You can add the new programming language support to Sahagin by implementing the Sahagin runtime library for the language you want to support. (See [Sahagin basic architecture](Basic architecture))

The Sahagin runtime library is called during test execution, and generates the [intermediate data](Intermediate data format). You have to implement the following two logic in the Sahagin runtime library.
- The [[SrcTree]] generation logic, which analyzes the test class definition and test method code body statically and generate the SrcTree.
- The [[RunResults]] generation logic, which hooks to the test method call and test code body each line execution at runtime and generates the RunResults.

## Sahagin runtime library implementation example in Java

We explain how the Java Sahagin runtime libary is implemented. This explanation will help you implement the Sahagin runtime library for the new language.