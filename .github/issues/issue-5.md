---
code: null
id: MDU6SXNzdWU0NDM3NDcxNTE=
databaseId: 443747151
number: 5
url: https://github.com/kamilsk/lift/issues/5
title: "forward mapping"
issueType: null
labels:
  - "type:refactoring"
assignees:
  - kamilsk
milestone: "[[milestone-1]]"
parent: null
issueFields: {}
state: CLOSED
stateReason: COMPLETED
duplicateOf: null
createdAt: 2019-05-14T07:12:54Z
updatedAt: 2019-05-30T15:45:11Z
lastEditedAt: null
closedAt: 2019-05-30T15:45:11Z
---

# forward mapping

ports are defined as one-to-one, for example, 6379 -> 6379, but it's not so flexible. some ports may be busy or not available. need possibility to define mapping for port forwarding.

`REDIS_PORT = 16379 (real is 6379)`
