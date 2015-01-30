You can add the new programming language support to Sahagin by implementing the Sahagin runtime library for the language you want to support. (See [Sahagin basic architecture](Basic architecture))

The Sahagin runtime library is called during test execution, and generates the [intermediate data](Intermediate data format). You have to implement the following two logic in the Sahagin runtime library.
- [[SrcTree]] generation logic, which analyzes the test code statically 
and generate the SrcTree.
- [[RunResults]] generation logic, which hooks to the test code at runtime and generates the RunResults.