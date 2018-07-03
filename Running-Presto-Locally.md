This will create a local instance of Presto, connected to the Stitch Fix Hive metastore.

See also the [Presto Deployment Docs](https://prestodb.io/docs/current/installation/deployment.html).

### Warnings
* This is intended for use only by the platform team, to develop and debug Presto. Data Scientists should always use the remote Presto instance.  
* You should always run Presto in read-only mode, with `access-control.name=read-only` in access-control.properties (this is covered by the instructions below). We do not want any writes to the Hive metastore coming from Presto.

## The Presto Server

### Requirements
* Java 8+
* Python 2.x

### Download and unpack
We use a version built from a Teradata fork (https://github.com/stitchfix/presto), which is more stable than the Facebook version. You can get it from the [Artifactory](http://artifactory.vertigo.stitchfix.com/artifactory/webapp/#/artifacts/browse/tree/General/releases/com/facebook/presto/presto-server).

e.g.
```bash
PRESTO_VERSION=0.167-t.1.0
curl -O http://artifactory.vertigo.stitchfix.com/artifactory/releases/com/facebook/presto/presto-server/${PRESTO_VERSION}/presto-server-${PRESTO_VERSION}.tar.gz
tar xvzf presto-server-$PRESTO_VERSION.tar.gz
rm presto-server-$PRESTO_VERSION.tar.gz
```

This should create a directory presto-server-$PRESTO_VERSION

### Config
This script should set up all of the config files:
```bash
cd presto-server-$PRESTO_VERSION
mkdir etc

## See the single machine setup in the Presto deployment docs.
cat <<EOF >etc/config.properties
coordinator=true
node-scheduler.include-coordinator=true
http-server.http.port=9080

discovery-server.enabled=true
discovery.uri=http://localhost:9080

query.client.timeout=5m
query.max-memory=800MB
query.max-memory-per-node=800MB
EOF

cat <<EOF >etc/node.properties
node.environment=production
node.id=ffffffff-ffff-ffff-ffff-ffffffffffff
EOF

cat <<EOF >etc/jvm.config
-server
-Xmx16G
-XX:+UseG1GC
-XX:G1HeapRegionSize=32M
-XX:+UseGCOverheadLimit
-XX:+ExplicitGCInvokesConcurrent
-XX:+HeapDumpOnOutOfMemoryError
-XX:+ExitOnOutOfMemoryError
EOF

cat <<EOF >etc/access-control.properties
access-control.name=read-only
EOF

mkdir etc/catalog

cat <<EOF >etc/catalog/hive.properties
connector.name=hive-hadoop2
hive.metastore.uri=thrift://core-hive-metastore.vertigo.stitchfix.com:9083
EOF
```

You should also be able to configure the data directory (where the logs get written to) with `node.data-dir` in  *`etc/node.properties`* but I got permissions errors when I tried.
e.g. `node.data-dir=/<path-to-log-dir>/`

### Set Python version
This doesn’t work with python 3 (see [ticket](https://github.com/prestodb/presto/issues/4678)), so if you are using pyenv set the version with `pyenv local 2.7.14` or similar in the presto-server directory.

### Run 
From the presto-server directory, run
`bin/launcher start`.
You should see the message `Started as <pid>`.
Logs go to `var/log/`.
The pid can also be found in `var/run/launcher.pid`.
Stop it with `bin/launcher stop`.

## The Presto client
### Set up
Download `presto-cli-...-executable.jar` from the [Presto CLI Docs](https://prestodb.io/docs/current/installation/cli.html) page. It's okay if this version doesn't match the server. 

Rename it to `presto`, make it executable with `chmod +x`.

### Run
From the folder containing the presto client you just downloaded, run
```bash
./presto --server localhost:9080 --catalog hive --schema prod
```

The port here should match the value of `http-server.http.port` in config/properties.
The hive catalog corresponds to etc/catalog/hive.properties.
You can change the value of `--schema` to connect to other schemas.

This should open a Presto prompt. Test it:
```
./presto --server localhost:9080 --catalog hive --schema prod
presto:prod> SHOW TABLES;
                              Table
-----------------------------------------------------------------
 aa_late_fixes
 aa_merch_hierarchy_view
 active_labeled_images
 active_skus_per_hizzy
 admin_users
 admin_users_history
 algo_quality
...
```
If the presto server didn't start properly, you will get an error: "Error running command: java.net.ConnectException: Failed to connect to localhost/0:0:0:0:0:0:0:1:9080".

You can exit the prompt by typing `exit`.

## Attaching a debugger
1.  Add the line 
```-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5005```
to the `etc/jvm.config` file.

1. Then go to the IntelliJ project with the code you want to debug (it could be the Presto core code, but in my case it was the presto-query-logger project). 
1. Go to the menu option Run/Edit Configurations. Add a new configuration of type 'remote'.
1. The default port will be 5005, which should match the address you added above.
1. Name the configuration (I use 'debug-5005') and save it.
1. Then use the menu option Run/ Debug 'debug-5005'.

## [Aside] Using a local Presto client with a remote Presto server.
You can also use the presto client to connect to the production Presto instance with 
```bash
./presto --catalog hive --schema prod --server presto.vertigo.stitchfix.com:8889
```
You may also want to add the Presto client to your path, to make it accessible elsewhere.