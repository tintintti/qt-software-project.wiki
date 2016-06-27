# Installation

Ruby version 2.3.0 and Rails version 4.2.6 required. Rest of dependencies are marked in Gemfile.

After cloning repository run `bundle install` and `rake db:migrate`

##### Mac OSX

You may need to run `bundle install --without production` due to incompatibility errors with PostgreSQL gem `pg`

# Deployment

Software is deployed in [heroku](http://qt-community-stats.herokuapp.com/). Instructions for heroku are found [here](https://devcenter.heroku.com/articles/git)

## Local deployment

Software can be run locally with

     rails s

and opening `localhost:3000` in your web browser.

### Configuring database

Database with data fetched 6/2016 can be used. Run the following commands

     mv db/filled_dev.sqlite3 db/development.sqlite3

If you want to fetch the data yourself, see instructions under [Database](https://github.com/tintintti/qt-software-project/wiki/Database)