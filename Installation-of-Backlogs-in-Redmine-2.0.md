This guide will help you to install Backlogs plugin for Redmine 2.x.

First of all you'll need to clone redmine:

    git clone https://github.com/edavis10/redmine
    cd redmine
    git checkout 2.0.3

> Unfortunately, there was a [bug](https://github.com/rails/rails/issues/5516) in Rails 3.2.3 which made it impossible to use Backlogs. 
> It is mandatory to use Redmine >= 2.0.2

Then you clone the Backlogs to the `plugins` folder

    cd plugins
    git clone https://github.com/backlogs/redmine_backlogs.git redmine_backlogs
    cd redmine_backlogs
    git checkout v0.9.x # use the latest tag

Backlogs depends on some native gems, so you need to install some native packages:

    sudo apt-get install ruby1.9.1-dev # for ruby 1.9, skip if you're using rvm    

Then you install all the required gems using bundle

    # in redmine folder
    # (skip development dependencies)
    bundle install --without test development
    # OR
    # to install to separate directory use --path
    # bundle install --path vendor/bundle --without test development

Then you set up your database.yml.

    # migrate
    RAILS_ENV=production bundle exec rake db:migrate
    # load redmine defaults
    RAILS_ENV=production bundle exec rake redmine:load_default_data
    # generate secret
    bundle exec rake generate_secret_token

Then you execute plugins migrations:

    bundle exec rake redmine:plugins:migrate RAILS_ENV=# your environment

Use backlogs install script for initial configuration:

    bundle exec rake redmine:backlogs:install RAILS_ENV=# your environment

## Optional steps

If you need to initialize your story positions based on existing priorities in Redmine (for example, if you've been using Redmine without Scrum and are now moving to Scrum/Backlogs), then execute the following migration (NOTE: this will reset the positions so make sure this is what you really want):

    bundle exec rake redmine:backlogs:position_from_priority RAILS_ENV=# your environment
