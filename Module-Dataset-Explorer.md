Here we describe the Dataset Explorer module through the use cases it supports, as shown below.
[[/images/use-cases/dsexplorer.png]]
# Building your dataset
Datasets provide the basis for developing machine learning models. For code quality assessment, datasets include [code snippets](https://github.com/Clean-CaDET/platform/wiki/Glossary#code-snippet) that have been annotated for the presence and severity of code smells or other quality issues. For example, we might label that a class suffers from the [Large Class](https://github.com/Clean-CaDET/platform/wiki/Glossary#large-class) code smell with a severity of 3, signaling that the class is a god class.

The Dataset Explorer enables configurable building of a dataset that is ready for labeling from one or more code repositories. The main success scenario has the following steps:
1. The researcher defines one or more URLs that point to code repositories. This can either be a location on the local disk, or a link to a repository hosting service, such as GitHub.
2. The Dataset Explorer invokes the Repository Compiler module, which processes the repository and its code to create a CaDET model of the project.
3. The researcher defines a filtering strategy either for each CaDET project or for all of them. The filtering strategy defines the criteria for excluding certain code snippets. Examples include excluding object constructor functions, functions with less than 5 lines of code, or classes with less than 4 fields.
4. The Dataset Explorer applies the filtering strategy and constructs the annotation-ready dataset.
5. The researcher supplies the code quality issues they would like to annotate, along with any heuristics that decompose this issue. We further describe our smells and heuristics model in our [Glossary](https://github.com/Clean-CaDET/platform/wiki/Glossary#code-smells).
6. The researcher selects the format for exporting the dataset. Currently only excel is supported.
7. The Dataset Explorer builds the template based on the heuristic model and populates it with instances from the dataset, delivering the output to the researcher.

The following figure illustrates an output of the described use case. Each code smell is represented by a single tab, where the heuristic columns are defined based on the heuristics model. The rows are populated from the prepared dataset, where each row is an instance from a project.
[[/images/use-cases/dsexplorer-output.png]]

# Querying annotated datasets
The Dataset Explorer comes with a modest annotated dataset that contains code snippets from the following C# projects (precise commit hash included in URL):
* [BurningKnight](https://github.com/egordorichev/BurningKnight/tree/a55594c11ab681087356af2c129c2d493eba4bd2)
* [ShopifySharp](https://github.com/nozzlegear/ShopifySharp/tree/a95f4e3b20dd5d14a1225a48aa2b7e8b3cb15547)
* [Core2D](https://github.com/wieslawsoltes/Core2D/tree/ca290ba82ac571439640af4cb248b2c1e42091d0)
* [ShareX](https://github.com/ShareX/ShareX/tree/c9a71ed00eda0e7c5a45237b9bcd3f8f614cda63)
* [OpenRA](https://github.com/OpenRA/OpenRA/tree/920d00bbae9fa8e62387bbff705ca4bea6a26677)
* [Jellyfin](https://github.com/jellyfin/jellyfin/tree/6c2eb5fc7e872a29b4a0951849681ae0764dbb8e)

Through the querying functionality, researchers can explore this starting set, as well as any additional annotations they import to explore:
* Code snippets for which annotators disagree regarding the presence or severity of a quality issue.
* Metrics regarding the annotated projects, such as total number of instances, number of positive instances, number of instances with severity X, etc.