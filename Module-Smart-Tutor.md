The Smart Tutor module hosts the educational aspect of Clean CaDET. It consists of four aggregates that collaborate to support a series of intelligent tutoring use cases.

With the [Content Model](#content-model), we are searching for ways to represent knowledge in a flexible structure that aligns with learning goals and outcomes. Our [Learner Model](#learner-model) gathers everything we know about the learner – their proficiencies, cognitive characteristics, and learning preferences. The [Instructor Model](#instructor-model) aggregates effective learning strategies and effectively delivers knowledge to its learner. It accomplishes this by examining who the learner is and determining the most suitable content it can offer. Finally, the [Progress Model](#progress-model) watches the leaner as they interact with the content and gathers data to update the learner model as it learns more about them.

The following communication diagram illustrates the main success scenario of our major use cases.
[[/images/architecture/smart-tutor.png|"Overview of the Smart Tutor conceptual architecture"]]

1. The first communication flow supports the interactive learning use case, where a learner explores the educational content offered by the platform. Once the learner requests educational content, the progress model check if the learner already explored the requested content and if so, retrieves the content from the [Content Model](#content-model). Otherwise, it asks the instructor to create a suitable set of learning objects (1.1). The instructor examines the learner's profile (1.2) and finds the most suitable content from the available data (1.3).
2. By monitoring the learners' progress through the educational content, educators can better understand which lectures or learning objects need to be enhanced or reworked. Furthermore, by consulting with the Instructor Model, educators can identify which learner profiles are less supported, helping them prioritize new educational content development.
3. Finally, by monitoring an individual's progress, the Tutor learns more about the learner and can over time offer a better educational experience.

# Content Model
The content model is charged with structuring and storing the learning objects that describe concepts from the quality code engineering domain. These include textual descriptions, images, videos, coding exercises, etc. related to concepts such as cohesion, coupling, good naming, etc. The diagram below models a subset of our content model.

[[/images/architecture/tutor-content-model.png|"Overview of the Content Model"]]

## Lectures
The _Lecture_, _KnowledgeNode_ and _LearningObjectSummary_ classes model the outline of a lecture. As an example, a Lecture dedicated to "Good Naming" might have the following three knowledge nodes (KNs):
1. A KN that presents the motivation and basic factual knowledge and heuristics regarding assigning good names to code identifiers (factual knowledge).
2. A KN that offers exercises and challenges where the learner performs refactoring and applies the heuristics (procedural knowledge).
3. A KN that explores the broader processes and implications of assigning meaningful names and how it relates to other clean code concepts (conceptual knowledge).

Each KN defines a learning objective and is composed of _LearningObjectSummaries_ - brief descriptions of what knowledge should be presented in this point in the lecture. Each _LearningObjectSummary_ can then be resolved by one or more _LearningObjects_, selected based on the learner's preferences.

## Learning Objects
Each _LearningObject_ presents a snippet of educational content such as a textual paragraph, a video, or a question that the learner answers.

Our learning objects (LOs) can roughly be divided into two categories, based on the learner's interaction method - passive (i.e., _Text_, _Image_, _Video_) and interactive (i.e., _Question_, _ArrangeTask_, _Challenge_). The passive LOs are data structures, while the interactive LOs contain logic for evaluating the correctness and providing feedback for any submissions the learner makes.

### Challenges
Challenges are interactive exercises that provide a training ground for real-world refactoring. We currently support a plugin for Visual Studio and [Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=CleanCaDET.clean-cadet) through which the learner can solve challenges hosted [here](https://github.com/Clean-CaDET/challenge-repository).

# Learner Model
The learner model hosts information related to the user. This includes an estimate of the user's current knowledge (discovered through progress tracking, testing, and event sourcing) and their personality traits (discovered through behavior patterns and grading of learning objects).

# Instructor Model
The glue that defines the Tutor's output is the instructional model, where we use recommender systems to build knowledge nodes of learning objects that best suit the user. The knowledge-based RS contains rules for constructing knowledge nodes defined by our professional instructors and clean code researchers. The collaborative-based RS augments these knowledge nodes to personalize the user's learning experience.

# Progress Model
TODO