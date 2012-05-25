This guide will help you to install Backlogs plugin for Redmine 2.x.

First of all you'll need to clone redmine rails 3 fork (links are here http://www.redmine.org/issues/4796 )

    git clone https://github.com/edavis10/redmine
    cd redmine
    git checkout 2.0.0

> Unfortunately, there is a bug in Rails 3.2.3 which makes it impossible to use Backlogs. https://github.com/rails/rails/issues/5516  The workarounds I've found is to comment out done_ratio: https://github.com/Vanuan/redmine/commit/20a2a68e1aa7a22bd5414f872176df4d821e1777 or use Rails 3-2-stable HEAD.

Then you clone the Backlogs to vendor/plugins folder

    cd vendor/plugins
    git clone https://github.com/backlogs/redmine_backlogs.git redmine_backlogs
    cd redmine_backlogs
    git checkout m

Then you install all required gems using bundle

    # in redmine folder:
    bundle install # redmine gems

    # to skip development dependencies use this:
    bundle install --without test development

    # to install to separate directory
    bundle install --path vendor/bundle

Then you set up your database.yml.

Then you do your migrations. The only difference from usual redmine installation is that rake db:migrate_plugins is not supported anymore. Instead you'll do:

    bundle exec rake redmine:plugins:migrate RAILS_ENV=# your environment

Or backlogs will do it for you:

    bundle exec rake redmine:backlogs:install RAILS_ENV=# your environment