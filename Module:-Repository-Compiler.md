The Repository Compiler ([code link](https://github.com/Clean-CaDET/platform/tree/master/RepositoryCompiler)) is a utility service that supports the main code quality analysis use case, as well as the use cases offered by the [*Dataset Explorer*](https://github.com/Clean-CaDET/platform/wiki/Module:-Dataset-Explorer). It revolves around two aggregates - the *CaDET Code Model* and *Repository Adapters*.

# Code Model
Clean CaDET is built with extensibility in mind, which includes supporting quality analysis of multiple programming languages. The CaDETModel is our abstract representation of the code graph and the metrics and features relevant for code smell detection. Currently we support modest C# processing and metric extraction.

# Repository Adapters
These adapters are meant to interact with code repositories (e.g., git) to retrieve any historical changes and features that might be interesting for the smell detection algorithms.