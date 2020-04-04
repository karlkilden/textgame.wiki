# Why Hjson

Hjson will be the dataformat of choice. The data will be small enough to not require a db. If it becomes needed, the db can still store hjson.

Hjson is a great format to write in because it's very human friendly, yet can easily translate into json and thus flow in the application.

Should hjson be deemed a deadend later on, it is migrated to json in minutes (all though any e.g. comments in hjson needs to moved to somewhere else.