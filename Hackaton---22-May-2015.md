# How to setup the environment

## Setup the project

Dependencies:
* >= PHP 5.4 with xdebug
* composer: https://getcomposer.org
* git flow: https://github.com/nvie/gitflow

INIT:
```
mkdir -p ~/spark/cli/hackaton
cd ~/spark/cli/hackaton
git clone git@github.com:sparkfabrik/sparktool.git . 
cd sparktool
composer self-update
composer install
wget -O .spark.yml https://gist.githubusercontent.com/paolomainardi/f9f648fe41bb72d33957/raw/19d043ba14af3a777db45edc588a1141df738458/gistfile1.txt
./spark.php
```

At the first run it creates a default configuration file in your home:
```
% cat ~/.spark/.spark.yml                                                                                                                                                       
spark:
    services:
        redmine_credentials:
            redmine_url:          ~
            redmine_api_key:      ~
    projects:
        redmine_project_id:   ~
    git:
        branch_pattern:       '%(story_prefix)-%(story_code)_%(issue_id)_%(story_name)'
```

Just setup the file as follows:
```
spark:
    services:
        redmine_credentials:
            redmine_url:          https://your.redmin.address.tld
            redmine_api_key:      [YOUR-API-KEY-WITHOUT-THE-BRACKETS]
    projects:
        redmine_project_id:   ~
    git:
        branch_pattern:       '%(story_prefix)-%(story_code)_%(issue_id)_%(story_name)'
```

Where [YOUR-API-KEY-WITHOUT-THE-BRACKETS] can be obtained from your Redmine account: https://your.redmin.address.tld/my/account

Congratulations, we are now ready to go, running `./spark.php redmine:search` you should see something like this:

```
% ./spark.php redmine:search
+------+------------+---------------------+---------+---------+-----------------+----------+--------+-----------+----------------------------------------------------+
| ID   | Created    | Updated             | Tracker | Version | Author          | Assigned | Status | Estimated | Subject                                            |
+------+------------+---------------------+---------+---------+-----------------+----------+--------+-----------+----------------------------------------------------+
| 8925 | 22-05-2015 | 22-05-2015 00:05:49 | Feature |         | John Doe        |          | New    |           | XMP-010 - Congratulate with the ne who wrote this  |
| 8924 | 22-05-2015 | 22-05-2015 00:05:36 | Feature |         | John Doe        |          | New    |           | XMP-009 - Feed the troll                           |
| 8923 | 22-05-2015 | 22-05-2015 00:05:45 | Feature |         | John Doe        |          | New    |           | XMP-008 - Walk like an egyptian                    |
| 8922 | 22-05-2015 | 22-05-2015 00:05:22 | Feature |         | John Doe        |          | New    |           | XMP-007 - Tamarrow never dies!                     |
| 8921 | 22-05-2015 | 22-05-2015 00:05:44 | Feature |         | John Doe        |          | New    |           | XMP-006 - Find the droids they were looking for    |
| 8920 | 22-05-2015 | 22-05-2015 00:05:02 | Feature |         | John Doe        |          | New    |           | XMP-005 - Find something new for this silly list   |
| 8919 | 22-05-2015 | 22-05-2015 00:05:08 | Feature |         | John Doe        |          | New    |           | XMP-004 - Deliver a message to Vasco Rossi         |
| 8918 | 22-05-2015 | 22-05-2015 00:05:48 | Bug     |         | John Doe        |          | New    |           | XMP-003 - Take a look at "The Purge" without pukin |
| 8917 | 22-05-2015 | 22-05-2015 00:05:56 | Bug     |         | John Doe        |          | New    |           | XMP-002 - Paolo Mainardi's dog is thirsty          |
| 8916 | 22-05-2015 | 22-05-2015 00:05:59 | Feature |         | John Doe        |          | New    |           | XMP-001 - Find who killed Laura Palmer             |
| 8915 | 22-05-2015 | 22-05-2015 00:05:21 | Feature |         | John Doe        |          | New    |           | XMP-000 - Check if the moon is made of cheese      |
+------+------------+---------------------+---------+---------+-----------------+----------+--------+-----------+----------------------------------------------------+
```

## How to make contributions

### GIT branch naming convention

* Convention: `ST-[ISSUE_NUMBER]_[issue_title]`
* Example: `ST-22_crete_phar_package_semantic_version`

Use git flow to create the branch:
`git flow feature start ST-22_crete_phar_package_semantic_version`

### GIT commit message

* Convention: `refs #ISSUE_NUMBER: Issue title - Commit message`
* Example: `refs #8: Redmine search - Change getRedmineClient with new API, refactor composer.json`


### Coding standard

We are using PSR2, to check your code run the following command:
`bin/phpcs --standard=PSR2 --error-severity=1 --warning-severity=8 src tests`
or more comfortably  
`tools/cscheck`

If you don't want to run head down to fix all possibile silly errors like blank spaces, indentations and wild brackets, you can make the machine work for you with  
`bin/phpcbf --standard=PSR2 [dir]`
or more comfortably
`tools/csfix`

Please note that the very same command is executed by travis-ci during the build, you are warned :)

### Execute the tests

As simple as `bin/phpunit`

Check the coverage: `open build/codeCoverage/index.html`