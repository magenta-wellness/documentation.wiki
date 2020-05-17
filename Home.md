[Status Codes](Response-Status-Codes)

[Persistence API](Persistence-API)

POSTGRESQL - PGSQL

**Create a User with full permissions**
```
create user invoicing_env with encrypted password 'password';
grant all privileges on database invoicing_env to invoicing_env;
```

**Create read-only Users**

```
create user db_user with encrypted password 'password';
GRANT CONNECT ON DATABASE db_name TO db_user;
-- This assumes you're actually connected to mydb..
GRANT USAGE ON SCHEMA public TO db_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO db_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT SELECT ON TABLES TO db_user;
```

Logging
https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.logging.html

MUST READ
## AWS EB CLI
https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3.html
https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb3-cli-git.html

**EB Store private keys**
https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/https-storingprivatekeys.html

**EB Security Group**
https://aws.amazon.com/fr/premiumsupport/knowledge-center/security-group-elastic-beanstalk/

**Update EB Enviroment Configs**
https://aws.amazon.com/fr/premiumsupport/knowledge-center/elastic-beanstalk-pass-variables/

.ebextensions
https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/ebextensions.html
https://forums.aws.amazon.com/thread.jspa?threadID=148067

composer req ... --no-dev

>  option_settings:

>    aws:elasticbeanstalk:container:php:phpini:

>      document_root: /public

>      composer_options: --no-dev


becaure with special characters in env variable
https://superuser.com/questions/429939/how-do-i-modify-an-environment-variable-with-special-characters

To setup a new AWS EB account
- Setup
    - eb init 
- Create env
    - eb create --single

https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/environment-configuration-methods-during.html#configuration-options-during-ebcli    
https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/environment-configuration-methods-before.html#configuration-options-before-savedconfig
https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb3-config.html

`eb config save --cfg saved-config`

Upload the saved configuration to S3:
`eb config put saved-config`

`eb config get saved-config`

`eb create --cfg saved-config EnvironmentNameDev`

https://stackoverflow.com/questions/2517190/how-do-i-force-git-to-use-lf-instead-of-crlf-under-windows

## AWS RDS Postgresql
https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.html#Appendix.PostgreSQL.CommonDBATasks.PostGIS

## PHP Sessions
https://nystudio107.com/blog/the-case-of-the-missing-php-session

DEV Workflow
- commit to git
    - git add .; git commit -m "Comment"; git push;
- deploy to AWS EB
    - eb deploy