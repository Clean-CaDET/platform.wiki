The Code Model ([code link](https://github.com/Clean-CaDET/platform/tree/master/CodeModel)) is our abstract representation of the code graph and the metrics and features relevant for code smell detection. It presents a utility service that supports the main code quality analysis use case, as well as the use cases offered by the [*Dataset Explorer*](https://github.com/Clean-CaDET/platform/wiki/Module-Dataset-Explorer).

## Main Classes
Below is a class diagram of the most significant segment of our CaDET code model ([code link](https://github.com/Clean-CaDET/platform/tree/master/CodeModel/CaDETModel)).
[[/images/architecture/code-model.png|"Overview of the use cases supported by Clean CaDET"]]


## Code Metrics
Currently, we support modest C# processing and metric extraction, where the full list of supported metrics can be found [here](https://github.com/Clean-CaDET/platform/blob/master/CodeModel/CaDETModel/CodeItems/CaDETMetrics.cs).

Notably, code metric calculation is error-prone for two reasons:

1. Many code metrics have multiple definitions. For example, some papers consider the LOC metric a simple count of newline characters. In contrast, others define that LOC ignores whitespace and comments (and some call this metric effective LOC - ELOC). Some view ELOC as ignoring all curly brackets, while others only ignore the method body-scoping brackets. When considering metrics calculated from the code graph, such as ATFD (access to foreign data), some papers consider invocations of accessors and mutators (i.e., getters and setters) to be the same as accessing the field, while others do not.
2. Many code metric definitions do not account for "syntactic sugar" and advanced language features, as many were designed ten to thirty years ago.

For these reasons, there is a high probability that some of our metric calculations are not correct or at least do not produce the same results as some other tools. Our metric calculations can be viewed [here](https://github.com/Clean-CaDET/platform/tree/master/CodeModel/CodeParsers/CSharp), and we welcome any feedback, issue submissions, or PRs that can help us enhance our calculations.

It is crucial to be aware of these ambiguities when working with metric calculation tools in general. Whichever tool is chosen, researchers should apply it consistently on their datasets to avoid introducing inconsistencies in their work.