---
code: null
id: MDU6SXNzdWU0NDM3NDU1MjM=
databaseId: 443745523
number: 4
url: https://github.com/kamilsk/lift/issues/4
title: "how to"
issueType: null
labels:
  - "type:docs"
assignees:
  - kamilsk
milestone: "[[milestone-1]]"
parent: null
issueFields: {}
state: CLOSED
stateReason: COMPLETED
duplicateOf: null
createdAt: 2019-05-14T07:08:23Z
updatedAt: 2019-05-16T08:08:38Z
lastEditedAt: 2019-05-16T08:08:13Z
closedAt: 2019-05-16T08:08:38Z
---

# how to

documentation
- [x] motivation
  Avito has an excellent PaaS which helps developers to run their services in Kubernetes clusters...
- [x] requirements
  - forward tool
  - avito tool
  - paas-service
  - EnvFile extension https://plugins.jetbrains.com/plugin/7861-envfile
- [x] good to have
```make
.PHONY: up
up:
	@avito service dev --no-watch

.PHONY: down
down:
	@avito service deletelocal

.PHONY: lift
lift:
	@lift env > bin/.env
```
- [x] step by step
  1. define all you need in `envs.local.env_vars`, storages and dependencies
  2. run `make up`
  3. run `eval $(lift up)`, or use IDE with `.env file` (`make lift`)
