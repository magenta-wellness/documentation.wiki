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
eb create --cfg savedconfig

https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/environment-configuration-methods-before.html#configuration-options-before-savedconfig
`eb config save --cfg account-manager`

Upload the saved configuration to S3:
`eb config put account-manager`

DEV Workflow
- commit to git
    - git add .; git commit -m "Comment"; git push;
- deploy to AWS EB
    - eb deploy