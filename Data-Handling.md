# Data Handling

## Forum data

## Git data

## Gerrit data
### Passed Changes
A change is considered passed, when it has a message containing the phrase "Continuous Integration: Passed".
The change has a field called created, which tells when the change was created, and the time when the change was passed is extracted from the CI: Passed -message, whose field 'date' tells when the message was created.

The amount of revisions is also gotten from the CI: Passed -message.