# Data Handling

## Forum data
Collection of topics (jsons) gathered from numerous API requests to https://forum.qt.io/. 

[self.fetch_and_save_newest_topics(n)](https://github.com/tintintti/qt-software-project/blob/master/lib/parse_topics.rb)
#### User postcounts
Array of all posts included in the collected topics are iterated through and the postcounts of each found user is calculated in the process. 

[self.user_postcounts](https://github.com/tintintti/qt-software-project/blob/master/app/classes/forum_handlers/user_handler.rb) 
#### Users by email provider
All unique email domains (e.g. gmail, hotmail, yahoo) are searched from the collection of users and the amount of each domain's appearance is counted. 

[self.users_by_email_provider](https://github.com/tintintti/qt-software-project/blob/master/app/classes/forum_handlers/user_handler.rb)


## Git data
#### Committers
#### Committer domains
#### Committers by activity
## Gerrit data
### Passed Changes
A change is considered passed, when it has a message containing the phrase "Continuous Integration: Passed".
The change has a field called created, which tells when the change was created, and the time when the change was passed is extracted from the CI: Passed -message, whose field 'date' tells when the message was created.

The amount of revisions is also gotten from the CI: Passed -message.