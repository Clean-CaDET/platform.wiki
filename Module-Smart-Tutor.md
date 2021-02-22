The Smart Tutor module hosts the educational aspect of Clean CaDET. It consists of three aggregates that support its intelligent tutoring, as illustrated below.
[[/images/architecture/smart-tutor.png|"Overview of the Smart Tutor conceptual architecture"]]
# Content Model
The content model is charged with structuring and storing the learning objects that describe concepts from the quality code engineering domain. These include textual descriptions, images, videos, coding exercises, etc. related to concepts such as cohesion, coupling, good naming, etc.

# Learner Model
The learner model hosts information related to the user. This includes an estimate of the user's current knowledge (discovered through progress tracking, testing, and event sourcing) and their personality traits (discovered through behavior patterns and grading of learning objects).

# Instructional Model
The glue that defines the Tutor's output is the instructional model, where we use recommender systems to build knowledge nodes of learning objects that best suit the user. The knowledge-based RS contains rules for constructing knowledge nodes defined by our professional instructors and clean code researchers. The collaborative-based RS augments these knowledge nodes to personalize the user's learning experience.