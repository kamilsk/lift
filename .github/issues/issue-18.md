---
code: null
id: MDU6SXNzdWU0NTg4NDM4NDc=
databaseId: 458843847
number: 18
url: https://github.com/kamilsk/lift/issues/18
title: "add possibility to merge other env vars"
issueType: null
labels:
  - "type:task"
assignees:
  - kamilsk
milestone: "[[milestone-1]]"
parent: null
issueFields: {}
state: CLOSED
stateReason: COMPLETED
duplicateOf: null
createdAt: 2019-06-20T19:54:14Z
updatedAt: 2020-09-05T16:23:22Z
lastEditedAt: null
closedAt: 2020-09-05T16:23:22Z
---

# add possibility to merge other env vars

```bash
$ lift --append|-a jira-123 env
merge(dep.vars, engine.vars, env_vars, envs.local.env_vars, envs.jira-123.env_vars)
```

<!-- 2019-08-06T09:22Z https://github.com/kamilsk/lift/issues/18#issuecomment-518587712
changes:

```bash
$ lift --before staging --before dev --after jira-xxx
```
-->

<!-- 2020-09-05T16:23Z https://github.com/kamilsk/lift/issues/18#issuecomment-687631995
won't do cause the main target of the tool is changed
-->
