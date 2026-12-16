# Experiment 1: Viva Questions and Answers

K Theja Reddy (24BCE0952), BCSE301P Software Engineering Lab. Project: MediTrack.

## 1. Why is the waterfall model a poor fit for most web applications today?

Waterfall runs each phase once and in order, so users see working software only at the end. Web applications usually have changing requirements (new features, changes in user behaviour, market feedback) and are released continuously. In Waterfall, a change discovered late means going back through requirements, design and coding, which is slow and costly. Testing also happens late, so defects pile up. Web teams instead need short feedback loops and frequent releases, which iterative and Agile models provide.

## 2. How does the V-Model link each development phase to a test level?

The V-Model places development phases down the left side of the V and test levels up the right side. Each left-side phase defines the tests for its matching right-side level:

| Development phase (left) | Matching test level (right) |
|---|---|
| Requirements analysis | Acceptance testing |
| System design | System testing |
| Architectural design | Integration testing |
| Module (detailed) design | Unit testing |

Coding sits at the bottom of the V. Test cases are written while each left-side document is produced, so every requirement can be traced to the test that proves it. In MediTrack, for example, the FEFO and recall-blocking requirements map to acceptance tests, and the dispensing-module design maps to JUnit unit tests.

## 3. What is the difference between incremental and iterative development?

- **Incremental:** the system is built and delivered in pieces. Each increment adds new, finished features on top of the previous ones (for example, release 1 has prescriptions, release 2 adds dispensing).
- **Iterative:** the same part of the system is revisited and refined in repeated cycles. Each iteration improves what already exists based on feedback (for example, the dispensing screen is reworked over several cycles).

Incremental means adding pieces; iterative means improving through repetition. Most modern methods, such as Scrum, combine the two.

## 4. Why is risk analysis central to the spiral model?

Boehm designed the Spiral model as a risk-driven process. Each loop of the spiral begins by identifying the biggest risks (technical, cost, schedule or requirements) and deciding how to reduce them, for example with a prototype or a simulation, before engineering work starts. The amount of effort, documentation and prototyping in each cycle depends on how risky that part is. Without risk analysis, Spiral is just a repeated Waterfall, so risk analysis is what drives every decision in the model.

## 5. When should a prototype be thrown away rather than evolved?

A prototype should be thrown away when it was built quickly only to clarify requirements, especially the user interface, and was not designed for quality. Typical reasons:

- it used shortcuts, hard-coded data or tools unsuitable for production;
- it ignores non-functional needs such as security, performance and maintainability;
- its architecture does not match the planned system design.

Evolving such a prototype would carry its weaknesses into the product. In MediTrack, the throw-away UI prototype for the dispensing and nurse screens is discarded once pharmacists and nurses approve the layout, because the real system must meet safety and audit requirements.

## 6. Name the three Scrum roles, the five events and the three artefacts.

- **Roles (accountabilities):** Product Owner, Scrum Master, Developers.
- **Events:** the Sprint, Sprint Planning, Daily Scrum, Sprint Review, Sprint Retrospective.
- **Artefacts:** Product Backlog, Sprint Backlog, Increment.

Each artefact has a commitment in the 2020 Scrum Guide: the Product Goal, the Sprint Goal and the Definition of Done.

## 7. Which XP practices support quality, and how?

| XP practice | How it supports quality |
|---|---|
| Test-first development (TDD) | Tests are written before code, so every feature is checked and defects are caught immediately |
| Pair programming | A second developer reviews code as it is written, catching errors and spreading knowledge |
| Continuous integration | Code is merged and tested many times a day, so integration problems are found early |
| Refactoring | Code structure is improved continually without changing behaviour, keeping it clean and maintainable |
| Small releases | Frequent releases give quick user feedback and limit how much can go wrong at once |
| Simple design and coding standards | Keep code easy to read, test and change |

## 8. Can a team combine two process models? Give an example.

Yes. Teams usually tailor and combine models to fit their project. Examples:

- **MediTrack (this project):** V-Model combined with Prototyping. The V-Model gives traceability for safety and audit, and a throw-away UI prototype in the requirements phase gives early user feedback.
- **Industry:** many medical-device and banking teams run Scrum sprints for development but add V-Model-style traceability and formal verification for regulators. Another common mix is Scrumban, which uses Scrum's roles and sprints with Kanban's work-in-progress limits.
