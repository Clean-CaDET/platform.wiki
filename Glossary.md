Here we define the common terms and vocabulary used by the Clean CaDET project to minimize ambiguity.

# General Terms
### Code Snippet
A logical unit of software code, including a function and class.

# Code Smells
Code smells are structures in code that indicate the presence of maintainability issues. A significant problem with code smells is their ambiguity. They are challenging to define, and software engineers have a different understanding of what a code smell is and which code suffers from code smells.

The following code smell definitions present a brief summary of our research into the various definitions, outlined in our recent paper [1]. Each code smell is decomposed into heuristics. A code snippet that suffers from a smell has one or more applicable heuristics that collectively determine the presence and severity of a smell. As an example, a God Class (severity 3 Large Class) will most likely be very long, complex, and responsible for many concerns.
 
### Large Class
We define a Large Class as a class that is considered by most engineers to be:
* Too long (e.g., measured in lines of code, the number of methods, and/or the number of fields)
* Too complex (e.g., measured in mysterious names, complex operations, the total or average complexity of its methods and inner classes, the complexity distribution over the class), and/or
* Fulfills too many semantically different responsibilities (e.g., measured through name analysis and/or concern metrics).

### Long Method
We define a Long Method as a function/method that is considered by most engineers to be:
* Too long (e.g., measured in lines of code, the number of variables)
* Too complex (e.g., measured in cyclomatic or cognitive complexity, the presence of mysterious names, magic numbers, or complex operations), and/or
* Fulfills too many semantically different responsibilities (e.g., measured through name analysis, concern metrics, regions in the code).

# References
[1] Luburić, N., Prokić, S., Grujić, K.G., Slivka, J., Kovačević, A., Sladić, G. and Vidaković, D., 2021. Towards a systematic approach to manual annotation of code smells.