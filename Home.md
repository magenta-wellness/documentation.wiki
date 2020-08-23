[Status Codes](Response-Status-Codes)

https://magenta-wellness.github.io/documentation/

Required Skills
. https://aws.amazon.com/blogs/opensource/continuous-delivery-spinnaker-amazon-eks/
. https://www.atlassian.com/git/tutorials/making-a-pull-request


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
## AWS EB
[AWS Elastic Beanstalk](AWS-Elastic-Beanstalk)
## AWS RDS Postgresql
https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.html#Appendix.PostgreSQL.CommonDBATasks.PostGIS

## PHP Sessions
https://nystudio107.com/blog/the-case-of-the-missing-php-session

DEV Workflow
- commit to git
    - git add .; git commit -m "Comment"; git push;
- deploy to AWS EB
    - eb deploy




Example command below will forward tcp from port 3000 of the WSL 2 client to port 3000 of the host OS.
netsh interface portproxy add v4tov4 listenport=3000 listenaddress=0.0.0.0 connectport=3000 connectaddress=172.18.28.x
netsh interface portproxy add v4tov4 listenport=22 listenaddress=0.0.0.0 connectport=22 connectaddress=172.22.53.240
Next allow incoming and outgoing ports on port 3000 in firewall.

https://www.cpqlinux.com/could-not-load-host-key-etcsshssh_host_rsa_key-issue-freebsd-linux/

