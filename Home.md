## Wiki Pages

[User Guide](https://github.com/stitchfix/aa-wiki/wiki/Presto-User-Guide)

[Runbook](Presto-Runbook)

[Publishing to the Artifactory](Publishing-Presto-to-the-Artifactory)

[Deploying Presto](Deploying-Presto)

[Running a local Presto server (dev only)](Running-Presto-Locally)


## Monitoring
[Query logs](https://kibana.daylight.stitchfix.com/_plugin/kibana/app/kibana#/dashboard/15147350-6aa5-11e8-a43d-65b35c46d948)  
[Cloudwatch](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#dashboards:name=Presto-Clusters)


## Deployments
|AA-Prod | AA-Staging | Partners (for [Looker](https://aa-looker.stitchfix.com/))
|------|-----|----|
|[UI](http://presto.vertigo.stitchfix.com:8889/) | [UI](http://presto-master.staging.vertigo.stitchfix.com/) | [UI](http://presto-partners-master.vertigo.stitchfix.com:8889/)
|[Pearlshell](https://pearl.daylight.stitchfix.com/bubbles/sf-presto-master)| Same as prod | [Pearlshell](https://pearl.daylight.stitchfix.com/bubbles/sf-presto-partners)
|[Master node spec](https://eve.daylight.stitchfix.com/specs/presto-master)| Same as prod  | [Master node spec](https://eve.daylight.stitchfix.com/specs/presto-partners-master)
|[Worker node spec](https://eve.daylight.stitchfix.com/specs/presto-worker)|Same as prod | [Worker node spec](https://eve.daylight.stitchfix.com/specs/presto-partners-worker)

## Other repos
[presto-query-logger](https://github.com/stitchfix/presto-query-logger)   
[~presto-kinesis~](https://github.com/stitchfix/presto-kinesis) (no longer used).


