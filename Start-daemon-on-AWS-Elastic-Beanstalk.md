Insert the following script to `.platform/hooks/postdeploy/rpush_config.sh`:

```
#!/bin/bash

EB_APP_DEPLOY_DIR=$(/opt/elasticbeanstalk/bin/get-config platformconfig -k AppDeployDir)
EB_APP_PID_DIR="${EB_APP_DEPLOY_DIR}tmp/pids"
EB_APP_USER=$(/opt/elasticbeanstalk/bin/get-config platformconfig -k AppUser)
RAILS_ENV=$(/opt/elasticbeanstalk/bin/get-config environment -k RAILS_ENV)

RPUSH_PID=$EB_APP_PID_DIR/rpush.pid
RPUSH_CONFIG=$EB_APP_DEPLOY_DIR/config/initializers/rpush.rb

cd $EB_APP_DEPLOY_DIR

if [ -f $RPUSH_PID ]
then
  su -s /bin/bash -c "bundle exec rpush stop \
    -e $RAILS_ENV \
    -p $RPUSH_PID \
    -c $RPUSH_CONFIG" $EB_APP_USER
fi

. /opt/elasticbeanstalk/support/envvars.d/sysenv

sleep 10

su -s /bin/bash -c "bundle exec rpush start \
  -e $RAILS_ENV \
  -p $RPUSH_PID \
  -c $RPUSH_CONFIG" $EB_APP_USER

exit 0
```