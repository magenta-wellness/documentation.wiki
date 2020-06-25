https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/platforms-linux-extend.html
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

