---
code: null
id: MDU6SXNzdWU0NDg5NjkzMzc=
databaseId: 448969337
number: 14
url: https://github.com/kamilsk/lift/issues/14
title: "problem with completion command"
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
createdAt: 2019-05-27T19:15:23Z
updatedAt: 2019-05-28T09:57:57Z
lastEditedAt: null
closedAt: 2019-05-28T09:57:57Z
---

# problem with completion command

```bash
$ lift completion -f bash
panic: unable to redefine 'f' shorthand in "completion" flagset: it's already used for "format" flag
```

<!-- 2019-05-28T09:57Z https://github.com/kamilsk/lift/issues/14#issuecomment-496449576
fixed by 9f77ef4a8b6c49624c9d7c467b440aaf7746820f
-->
