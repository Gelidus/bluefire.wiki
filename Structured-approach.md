**This page is under construction**

## Structure of project

```
\
 |-configs # all configurations are stored here
 |-controllers
 |-models # models for services which are defined in configs/connections.coffee
 |-sessions # e.g. AdminSession, SecureSession
 |-tasks
 |-app.coffee # application starting point
 |-Application.coffee # main application class
```

## Configurations (configs)
Folder that stores all configuration files. There configurations are auto-loaded when install is called:

**config.js/coffee** - main configuration for application. Also parser configuration belongs here

Basic configuration file may look like this (with default packetbuddy parser):
```coffee
module.exports = {
	configuration: "debug" # may also be release

	port: 8888
}
```

You may also want to communicate using _XML_. You should use **packetbuddyxml** instead, while config may look like this:
```coffee
module.exports = {
	environment: "dev" # dev or some kind of your environment

	port: 8888
	
	parser: "packetbuddyxml"
	packetbuddyxml: {
		rootNode: "packet"
		conditionField: "opcode"
	}
}
```


**connections.js/coffee** - all services should be registered here

**Under construction**

**packets.js/coffee** - server and client packets

packets configuration file may look like this. Head segment is prefix of each and every packet sent. ClientPackets segment represents all packets that client may send, ServerPackets all packet that server may send.
```coffee
module.exports = {

	Head: [ opcode: "uint32le" ]

	# Client side packets
	ClientPackets: {
		CPing: [
			opcode: 0
		,	value: "stringle"
		]
	}

	# Server side packets
	ServerPackets: {
		SPing: [
			opcode: 0
		,	value: "stringle"
		]
}
```

**routers.js/coffee** - routes for packets

## Controllers (controllers)

## Models (models)

## Sessions (sessions)

## Tasks (tasks)