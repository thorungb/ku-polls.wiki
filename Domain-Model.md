## Project Domain Model

### Class Diagram
![Domain model](https://github.com/thorungb/ku-polls/assets/112929023/316841f2-94e8-4312-bf1e-d7bfbbe93682)

### Entities
* `User` represents a voter who can submit a vote.
* `Vote` represents a vote made by a voter.
* `Choice` represents a choice for a poll question.
* `Question` represents a poll question.

### Relationships
* A `User` can submit the `Vote`.
* A `Vote` is selected by `User`.
* A `Choice` can be selected from a `Vote`.
* A `Choice` belongs to one `Question`.
* A `Question` can have multiple `Choices`.
