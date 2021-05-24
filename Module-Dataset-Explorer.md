Here we describe the [Dataset Explorer](https://github.com/Clean-CaDET/platform/tree/master/DataSetExplorer) module through the use cases it supports, including:

1. Building an annotation-ready dataset and exporting it to an excel file.
2. Determining dataset instances that require further annotations (e.g., those annotated by a single annotator or where there is no consensus for the final label).
3. Calculating annotation consistency regarding code metrics for one or multiple annotators.

The module works with the dataset entity, whose class diagram is given below.

[[/images/architecture/dataset-class.png]]

The _DataSet_ contains _DataSetInstances_ that map to a specific code snippet (class or function). Each instance contains a code link (the URL of the repository and the location of the particular code snippet, including start and end line of code). It also contains the metrics of the code snippet, defined in our [Code Model](https://github.com/Clean-CaDET/platform/wiki/Module-Code-Model#code-metrics).

Each instance can have one or mote _DataSetAnnotations_ that represent the annotators opinion if the code snippet is affected by some _CodeSmell_, what the severity of the smell is, and which _SmellHeuristics_ helped the annotator make this annotation.

# Building your dataset
Datasets provide the basis for developing machine learning models. For code quality assessment, datasets include [code snippets](https://github.com/Clean-CaDET/platform/wiki/Glossary#code-snippet) that have been annotated for the presence and severity of code smells or other quality issues. For example, we might label that a class suffers from the [Large Class](https://github.com/Clean-CaDET/platform/wiki/Glossary#large-class) code smell with a severity of 3, signaling that the class is a god class.

The Dataset Explorer enables configurable building of a dataset that is ready for labeling from one or more code repositories. The main success scenario has the following steps:
1. The researcher defines one or more URLs that point to code repositories. This can either be a location on the local disk, or a link to a repository hosting service, such as GitHub.
2. The Dataset Explorer invokes the [Code Model](https://github.com/Clean-CaDET/platform/wiki/Module-Code-Model) module, which processes the code to create a CaDET model of the project.
3. The researcher defines a filtering strategy either for each CaDET project or for all of them. The filtering strategy defines the criteria for excluding certain code snippets. Examples include excluding object constructor functions, functions with less than 5 lines of code, or classes with less than 4 fields.
4. The Dataset Explorer applies the filtering strategy and constructs the annotation-ready dataset.
5. The researcher supplies the code quality issues they would like to annotate, along with any heuristics that decompose this issue. We further describe our smells and heuristics model in our [Glossary](https://github.com/Clean-CaDET/platform/wiki/Glossary#code-smells).
6. The researcher selects the format for exporting the dataset. Currently only excel is supported.
7. The Dataset Explorer builds the template based on the heuristic model and populates it with instances from the dataset, delivering the output to the researcher.

The following figure illustrates an output of the described use case. Each code smell is represented by a single tab, where the heuristic columns are defined based on the heuristics model. The rows are populated from the prepared dataset, where each row is an instance from a project.
[[/images/use-cases/dsexplorer-output.png]]