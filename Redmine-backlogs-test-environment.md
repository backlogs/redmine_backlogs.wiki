The following lines are from the travis configuration:

```bash
export PATH_TO_REDMINE=# path to the redmine repo (will be created)
export PATH_TO_BACKLOGS=# path to the backlogs repo (will be created)
export WORKSPACE=#path to directory with database.yml file (database.yml should exist)
# uncomment one line:
# export REDMINE_VER=2 # for redmine 2.x
# export REDMINE_VER=1 # for redmine 1.x

$PATH_TO_BACKLOGS/redmine20_install.sh -r # clone redmine
$PATH_TO_BACKLOGS/redmine20_install.sh -i # install
$PATH_TO_BACKLOGS/redmine20_install.sh -t # run tests
$PATH_TO_BACKLOGS/redmine20_install.sh -u # uninstall (optional)
```