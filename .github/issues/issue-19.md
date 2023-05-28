---
code: null
id: MDU6SXNzdWU0NjA4MDUwNTQ=
databaseId: 460805054
number: 19
url: https://github.com/kamilsk/lift/issues/19
title: "full support defaults of go.avito.ru/gl/redis"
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
createdAt: 2019-06-26T07:25:05Z
updatedAt: 2020-09-05T16:22:10Z
lastEditedAt: null
closedAt: 2020-09-05T16:22:09Z
---

# full support defaults of go.avito.ru/gl/redis

```
"REDIS_HOST"
"REDIS_PORT"
"REDIS_DATABASE"
"REDIS_MAX_ACTIVE"
"REDIS_MAX_IDLE"
"REDIS_CONNECT_TIMEOUT"
"REDIS_IDLE_TIMEOUT"
"REDIS_READ_TIMEOUT"
"REDIS_WRITE_TIMEOUT"

"REDIS_SHARDED_HOST"
"REDIS_SHARDED_PORT"
"REDIS_SHARDED_MAX_ACTIVE"
"REDIS_SHARDED_MAX_IDLE"
"REDIS_SHARDED_CONNECT_TIMEOUT"
"REDIS_SHARDED_IDLE_TIMEOUT"
"REDIS_SHARDED_READ_TIMEOUT"
"REDIS_SHARDED_WRITE_TIMEOUT"
```

```go
type Options struct {
	network        string
	host           string
	port           int
	db             int
	maxActive      int
	maxIdle        int
	connectTimeout time.Duration
	idleTimeout    time.Duration
	readTimeout    time.Duration
	writeTimeout   time.Duration
}

var defaultOptions = Options{
	network:        "tcp",
	db:             -1,
	connectTimeout: defaultConnectionTimeout,
	port:           6379,
}
```

<!-- 2020-09-05T16:22Z https://github.com/kamilsk/lift/issues/19#issuecomment-687631849
won't do cause the main target of the tool is changed
-->
