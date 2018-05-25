```yaml
engine: jenkins
name: presto-server-build
owner_email: compute-infrastructure@stitchfix.com
description:
  |
    Build the Presto Server zip and deploy to the artifactory.
    See https://github.com/stitchfix/presto/wiki/Publishing-Presto-to-the-Artifactory for more information.

workflow:
  params:
    source_branch: release-0.167-t.1.0
  tasks:
    - task_id: run
      parents: []
      action:
        run_flotilla:
          alias: jvm-build-runner
          cluster: flotilla-adhoc
          env:
            SOURCE_REPO: presto
            SOURCE_BRANCH: '{{source_branch}}'
            PREP_COMMAND: ./prepcreds.bash
            COMMAND: mvn -DskipTests clean deploy --settings settings.xml
          attempts: 1
  timeout_seconds: 1200
```