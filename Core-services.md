**This page is under construction**

Bluefire core provides some basic services which can be used when using non-structured approach or extending functionality. All core services are registered in global application Injector.

_Don't create service names starting with $ sign. These names are reserved by the framework!_

**Main Core Services**:
- *$connection* - provides Connection API for the TCPAcceptor or TCPConnector.
- *$router* - handles routes, their controllers and/or actions.
- *$service* - provides Services API for databases, models, cache services etc.
- *$taskmgr* - stores tasks that can be performed on the given context (eg. session or some service)
- *$protocol* - current protocol that should be used to send and receive packets

Example usage in non-structured approach:
```coffeescript
Application = require('bluefire').Application

app = new Application()

# you may inject just some or in different order, injector will handle that
app.config ($connection, $router, $service, $taskmgr) ->
  # do something with services
```