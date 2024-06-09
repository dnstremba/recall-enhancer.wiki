# Operation Contracts
## Contract CO1: startReviewSession
| Operation: | startReviewSession() |
| ------------- | ------------- |
| Cross References: |Uses Cases: Recall Items |
| Preconditions: | None. |
| Postconditions: | <ul><li>A ReviewSession rs was created</li></ul> |
## Contract CO2: completeRepetition
| Operation: | completeRepetition(repetitionId: RepetitionId, responseRate: integer) |
| ------------- | ------------- |
| Cross References: |Uses Cases: Recall Items |
| Preconditions: | There is review session underway. |
| Postconditions: | <ul><li>A Repetition completedRepetition was associated with the current ReviewSession based on repetitionId match</li><li>A Repetition createdRepetition was created</li><li>createdRepetition.responseRate became responseRate </li></ul> |