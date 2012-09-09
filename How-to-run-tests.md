Create a link to the `spec` folder in redmine root:

```
cd $REDMINE_ROOT
ln -s spec ./plugins/redmine_backlogs/spec
```

Run all tests:

```
bundle exec rspec spec
```

Run a specific test:

```
bundle exec rspec spec/some_spec.rb
```