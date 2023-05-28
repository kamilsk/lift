---
code: null
id: MDU6SXNzdWU0NDQ4MDU2MTI=
databaseId: 444805612
number: 7
url: https://github.com/kamilsk/lift/issues/7
title: "exclude duplicates"
issueType: null
labels:
  - "type:bug"
assignees:
  - kamilsk
milestone: "[[milestone-1]]"
parent: null
issueFields: {}
state: CLOSED
stateReason: COMPLETED
duplicateOf: null
createdAt: 2019-05-16T07:51:38Z
updatedAt: 2019-05-25T05:55:35Z
lastEditedAt: 2019-05-16T07:51:49Z
closedAt: 2019-05-25T05:55:35Z
---

# exclude duplicates

```bash
$ lift forward -f testdata/app.toml
forward -- demo-local-mongodb- 27017 demo-local-postgresql- 5432 demo-local-rabbitmq- 5672 5672 demo-local-redis- 6379 demo-local-sphinx- 9306
```

**demo-local-rabbitmq- 5672 5672**

<!-- 2019-05-16T08:06Z https://github.com/kamilsk/lift/issues/7#issuecomment-492963911
- [ ] add trailing `;` for last entry of `lift up`
-->
