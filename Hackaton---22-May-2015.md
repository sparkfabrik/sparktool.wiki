# How to setup the environment

## Setup the project

Dependencies:
* >= PHP 5.4 with xdebug
* composer: https://getcomposer.org

INIT:
```
mkdir -p ~/spark/cli/hackaton
cd ~/spark/cli/hackaton
git clone git@github.com:sparkfabrik/sparktool.git . 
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
            redmine_url:          https://projects.agavee.com
            redmine_api_key:      [YOUR-API-KEY-WITHOUT-THE-BRACKETS]
    projects:
        redmine_project_id:   ~
    git:
        branch_pattern:       '%(story_prefix)-%(story_code)_%(issue_id)_%(story_name)'
```

Where [YOUR-API-KEY-WITHOUT-THE-BRACKETS] can be obtained from your redmine account: https://projects.agavee.com/my/account