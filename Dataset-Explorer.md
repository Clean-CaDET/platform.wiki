Here we describe the Dataset Explorer module through the use cases it supports.

# Building your dataset
Datasets provide the basis for developing machine learning models. For code quality assessment, datasets include [code snippets](https://github.com/Clean-CaDET/platform/wiki/Glossary#code-snippet) that have been annotated for the presence and severity of code smells or other quality issues. For example, we might label that a class suffers from the [Large Class](https://github.com/Clean-CaDET/platform/wiki/Glossary#large-class) code smell with a severity of 3, signaling that the class is a god class.

The Dataset Explorer provides several functions for assisting researchers with developing their dataset. These include:
* Configurable building of a dataset that is ready for labeling from one or more code repositories.
* Determining disagreement between annotators from imported annotations.

## Annotation-ready dataset
