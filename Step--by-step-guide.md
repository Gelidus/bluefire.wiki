### This page is under construction

## Downloading everything you need

All you need to do is run npm and it will install all dependencies that are needed for you to go.

Note: you can use --production flag if you don't want any development modules
```bash
$ npm install -g bluefire
```

## Creating new project

Creating new Bluefire project is easy. Running "new" command will create new folder "my_project_name" in your current folder. This folder will include the whole structure of your project.
```bash
$ bluefire new my_project_name
```

## Your first packet

Head into the **configs/packets** file. We will now register two same packets. Why two? One is from server and second from client.

Notice the "Head" object of configuration file. This part will be attached to every of your packet, no matter what. You can then specify default value of "Head" fields in every packet.

There are two namespaces, ClientPackets and ServerPackets. Each of them represents packets sent by them. 

```coffee
module.exports = {
  Head: [
    opcode: 'uint8'
  ]

  ClientPackets: {
    Ping: [
      opcode: 0 # means default value of opcode for this packet is 0
    , value: 'stringle'
    ]
  }

  ServerPackets: {
    Ping: [
      opcode: 0 # means default value of opcode for this packet is 0
    , value: 'stringle'
    ]
  }
}
```

## Writing Ping packet controller