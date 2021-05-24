The Code Model ([code link](https://github.com/Clean-CaDET/platform/tree/master/CodeModel)) is our abstract representation of the code graph and the metrics and features relevant for code smell detection. It presents a utility service that supports the main code quality analysis use case, as well as the use cases offered by the [*Dataset Explorer*](https://github.com/Clean-CaDET/platform/wiki/Module-Dataset-Explorer).

## Main Classes
Below is a class diagram of the most significant segment of our CaDET code model ([code link](https://github.com/Clean-CaDET/platform/tree/master/CodeModel/CaDETModel)). The CaDETModel is built from source code using our CodeParser, which presents the second major package of this module ([code link](https://github.com/Clean-CaDET/platform/tree/master/CodeModel/CodeParsers)). It ignores external code (e.g., built in classes and methods, such as from the System namespace; imported packages), and creates objects only for the supplied classes.

[[/images/architecture/code-model.png|"Code model class diagram"]]

The _CaDETClass_ and _CaDETMember_ present the most sophisticated part of the CaDETModel. While the _CaDETClass_ maps to a class, the _CaDETMember_ maps to executable members of a class, such as a method, constructor, or property (i.e., getter/setter). These classes help build the code graph, and include:
* Structural connections, where a _CaDETClass_ has a list of _Fields_, a list of executable _Members_, links to its _Parent_ and _OuterClass_, while a _CaDETMember_ knows its _ReturnType_, _Variables_, _Parameters_, and _Parent_.
* Access and invocation connections, where the _CaDETMember_ knows which _Fields_ and _Accessors_ (including Mutators) it accesses, and which _Methods_ it invokes.
* The source code of the code snippet.
* A collection of metrics described below.

The _CaDETProject_ encapsulates the list of compiled classes, read from a folder or supplied as an array of strings to the CodeParser. It can optionally include any discovered syntax errors in the code and _CodeLocationLinks_.

The _CodeLocationLinks_ map the discovered code snippets (i.e., classes and members) to specific files and lines of code. They are a utility used by the _Dataset Explorer_ to create more usable datasets. Each link enables easy access to the code snippet, as shown with this [CreateProjectWithCodeLinks method example](https://github.com/Clean-CaDET/platform/blob/74af0c747aeab8de45b3ca62ca7b705df09d8ce1/CodeModel/CodeModelFactory.cs#L38-L43).

## Code Metrics
Currently, we support modest C# processing and metric extraction, where the full list of supported metrics can be found [here](https://github.com/Clean-CaDET/platform/blob/master/CodeModel/CaDETModel/CodeItems/CaDETMetrics.cs).

Notably, code metric calculation is error-prone for two reasons:

1. Many code metrics have multiple definitions. For example, some papers consider the LOC metric a simple count of newline characters. In contrast, others define that LOC ignores whitespace and comments (and some call this metric effective LOC - ELOC). Some view ELOC as ignoring all curly brackets, while others only ignore the method body-scoping brackets. When considering metrics calculated from the code graph, such as ATFD (access to foreign data), some papers consider invocations of accessors and mutators (i.e., getters and setters) to be the same as accessing the field, while others do not.
2. Many code metric definitions do not account for "syntactic sugar" and advanced language features, as many were designed ten to thirty years ago.

For these reasons, there is a high probability that some of our metric calculations are not correct or at least do not produce the same results as some other tools. Our metric calculations can be viewed [here](https://github.com/Clean-CaDET/platform/tree/master/CodeModel/CodeParsers/CSharp), and we welcome any feedback, issue submissions, or PRs that can help us enhance our calculations.

It is crucial to be aware of these ambiguities when working with metric calculation tools in general. Whichever tool is chosen, researchers should apply it consistently on their datasets to avoid introducing inconsistencies in their work.