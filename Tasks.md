**This page is under construction**

Tasks(Jobs) should be stored in the _tasks_ folder in the project. When loading, _only_ modules with suffix _Job_ or _Task_ will be loaded, so you can store helpers etc. in the tasks folder.

Each Task module should consist of one implementation of task. Here are some examples:

Simple ping task example
```coffee
# PingTask
exports = {
  options: {
    repeat: true
    repeatTimes: -1 # infinitely
    timeout: 3000 # every 3 seconds
  }

  action: (session) -> # context is session here
    session.send("Ping", { value: "abcd" })
}
```

Example where context is database and we want to do some logic on it
```coffee
# DatabaseRefreshTask
exports = {
  options: {
    repeat: false # not repeating, this is used just when we need it
    timeout: 1000 # after one second
  }

  action: (database) -> # context is session here
    database.checkForChanges()
    database.reloadChanges()
}
```