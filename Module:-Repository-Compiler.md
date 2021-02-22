The Repository Compiler ([code link](https://github.com/Clean-CaDET/platform/tree/master/RepositoryCompiler)) revolves around two aggregates - the *CaDET Code Model* and *Repository Adapters*.

# Code Model
Clean CaDET is built with extensibility in mind, which includes supporting quality analysis of multiple programming languages. The CaDETModel is our abstract representation of the code graph and the metrics and features relevant for code smell detection.

# Repository Adapters
These adapters are meant to interact with code repositories (e.g., git) to retrieve any historical changes and features that might be interesting for the smell detection algorithms.