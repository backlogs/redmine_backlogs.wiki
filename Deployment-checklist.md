To make a new release you'll need to make several things.

1. update the changelog and check it in. Running ./lib/tasks/changelog.rb will output a list of changes you can tailor as a start
2. Run ./lib/tasks/tag.rb. This will update the list of contributers, tag a release and push it, then update the website
3. Announce the release.