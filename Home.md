[Amazon SQS Messenger Transport Broker](https://www.linkedin.com/pulse/how-use-amazon-sqs-symfony-4-siar%C5%BEuk-piatro%C5%ADski/)

MUST READ
AWS EB CLI
https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3.html
https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb3-cli-git.html

.ebextensions
https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/ebextensions.html
https://forums.aws.amazon.com/thread.jspa?threadID=148067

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

DEV Workflow
- commit to git
    - git add .; git commit -m "Comment"; git push;
- deploy to AWS EB
    - eb deploy