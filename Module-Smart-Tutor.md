The Smart Tutor module hosts the educational aspect of Clean CaDET. It consists of four aggregates that support its intelligent tutoring, as illustrated below.
[[/images/architecture/smart-tutor.png|"Overview of the Smart Tutor conceptual architecture"]]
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

# Learner Model
The learner model hosts information related to the user. This includes an estimate of the user's current knowledge (discovered through progress tracking, testing, and event sourcing) and their personality traits (discovered through behavior patterns and grading of learning objects).

# Instructional Model
The glue that defines the Tutor's output is the instructional model, where we use recommender systems to build knowledge nodes of learning objects that best suit the user. The knowledge-based RS contains rules for constructing knowledge nodes defined by our professional instructors and clean code researchers. The collaborative-based RS augments these knowledge nodes to personalize the user's learning experience.

# Progress Model
TODO