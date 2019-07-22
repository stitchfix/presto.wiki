# Presto Runbook

## Info

We have two clusters, `presto` (for AA) and `presto-partners` (for Looker). Each is comprised of one master and several worker nodes.

[Presto UI](http://presto.vertigo.stitchfix.com:8889/)
[Presto Partners UI](http://presto-partners-master.vertigo.stitchfix.com:8889/ui/)
[Cloudwatch](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#dashboards:name=Presto-Clusters)

Kafka query log topics:  
http://dmv.keyhole.vertigo.stitchfix.com/#/topics/aa.presto  
http://dmv.keyhole.vertigo.stitchfix.com/#/topics/aa.presto-partners.query_log

See https://github.com/stitchfix/presto/wiki/Pages-about-Presto for build / deployment.

## Troubleshooting

### Master versus Task nodes

The master node is the coordinator and is what serves up the presto UI.  All other nodes are worker nodes.  Most stuff you will do on the master node, but in some cases you'll need to go to one of the task nodes.  (see notes above on how to find these nodes)

### Log directory
`/var/presto/data/var/log` because ...

### Health info

Getting info on health: use the Presto UI and the monitoring section on the AWS console page above.  If 
there is a real problem, the Presto UI will either: 1) show a lot of queries highlighted in RED, clicking
on any of these will give a stack trace from the logs, 2) the UI will not respond at all indicating a
serious issue affecting the server.

On the master node, you can run (with sudo): `/stitchfix/presto-health.sh`.  You will get a short output like
this:
```
----- Presto Health Overview -----
Open files by presto process: 1236
Errors in last 200 lines of log: 0
Errors in last 200 lines of hive metastore log: 0
```

(if you read this script you can see the locations of the log files if you need to look deeper)

### Handling issues

The main ways to solve issues are: 
1) killing problem queries
2) restarting presto server on the master node
3) restarting the hive metastore process on the master node
4) restarting presto server on a task node  

These steps will fix almost everything except actual bugs in Presto or one of the connectors.  Most of the time you'll work on the master node but in one situation below, restart presto on a *task* node.

#### Server Issues

Symptoms of serious server problems (one or more of the following): 
 - Presto UI is not responding
 - Presto UI shows a high number of failed queries, and health check shows many errors in the server log
 - Health check above shows high number of errors in the server log and a large number of open files 
 (this is caused by a cluster downsize which Presto does not handle very well)
 - People complain on the presto spark channel that queries are stalling or not running

Solution is to restart presto server on the master node: `service sf-presto restart`.

#### Error "too many errors talking to a worker node"

Look for the IP address in the exception message of one or more failed queries (check several to see if it's the same instance).  It's easier to search for this using the Instances section of the EC2 console rather than EMR.

1) If the instance has been disabled: the master node may not realize the node is lost.  In this case, restart presto on the master node so it will reset the discovery service.

2) If the instance is still active, log into that instance, check the logs for errors, remove `/var/presto/data/java_pid*.hprof"` if it exists (it tends to fill up one of the disks), and restart presto-server on that instance (also `service sf-presto restart`).

##### Hprof issues
More frequently, the looker cluster worker has been getting "too many errors talking to a worker node" when it is under too much load. It seems to be that the workers are dumping hprof files and then after restart don't have enough disk space to run queries. Here are some unfollow helper commands for that situation.
```
export ASG_NAME=presto-partners-worker-infra-v6
asgcommand run_command --asg_name ${ASG_NAME} --command "sudo ls -lah /var/presto/data/java_pid*.hprof"
asgcommand run_command --asg_name ${ASG_NAME} --command "sudo rm /var/presto/data/java_pid*.hprof"
asgcommand run_command --asg_name ${ASG_NAME} --command "sudo /etc/init.d/sf-presto restart"

```

#### Metastore issues (Most probably out of date.)

(See https://github.com/stitchfix/aa-wiki/wiki/Data-Infrastructure-Runbook#hive-meta-store-service instead?)


Lately the Presto hive metastore process has been more stable.  We also have the `hive-canary` cron job that
pings the hive metastore with the test query every minute, and has the ability to kill/restart the process
automatically if something is wrong.

Symptoms of problems:
 - Presto UI shows a high number of failed queries where the error shows a problem connecting
to the hive metastore
 - Presto health script shows a high number of errors in the hive metastore log and likely also the
 server log

The hive canary should take care of this automatically.  Check that this cron is running, and see if it
has already taken care of the problem:
* log: `/var/log/stitchfix/hive-canary`
* cron spec: `/etc/cron.d/hive-canary`
* script itself: `/stitchfix/hive-canary.sh`


If you need to manually restart, one of these approaches should work:
* `initctl restart hive-hcatalog-server`
* Find the process id and kill it : `ps -ef | grep hive-hcatalog`  Then given the PID: `kill -9 <PID>`



