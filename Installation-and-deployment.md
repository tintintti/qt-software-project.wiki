# Installation

Ruby version 2.3.0 and Rails version 4.2.6 required. Rest of dependencies are marked in Gemfile.

After cloning repository run `bundle install`

##### Mac OSX

You may need to run `bundle install --without production` due to incompatibility errors with PostgreSQL gem `pg`

# Deployment

Software is deployed in [heroku](http://qt-community-stats.herokuapp.com/). Instructions for heroku are found [here](https://devcenter.heroku.com/articles/git)

## Local deployment

Software can be run localling with

     rails s

and opening `localhost:3000` in your web browser.