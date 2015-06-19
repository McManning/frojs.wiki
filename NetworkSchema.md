This is a JSON-Schema file describing the structure of network messages transmitted between the client and a frojs-compliant server.

Network messages are simple JSON, transmitted over WebSockets. While we are not currently using [socket.io](http://socket.io/), it is expected to be ported to socket.io soon to avoid portability issues of directly talking to WebSockets. 

### Client Messages
Network messages from the client to a frojs-compliant server.
```yaml
$schema: "http://json-schema.org/draft-04/schema#"
title: Network messages from the client to a frojs-compliant server.
definitions:
  Auth:
    description: |
      Authenticate with the server and send our initial 
      entity information.
    properties:
      id:
        enum:
          - auth
        required: true
      token:
        type: string
        description: |
          Secret token between a map/entity provider service 
          and the server to verify client identity.
        required: true
      user:
        type: string
        description: Unique username for the client
        deprecated: true
      nick:
        type: string
        description: Displayed nickname for the client
        required: true
      world:
        type: string
        description: |
          Specific world ID the client wishes to access, for  
          server instances that can manage multiple worlds.
      avatar:
        type: string
        description: URL to the JSON Avatar metadata for the entity
      x:
        type: integer
        description: X position (in pixels) of the spawned entity
      y:
        type: integer
        description: Y position (in pixels) of the spawned entity
      z:
        type: integer
        description: Z-order of the spawned entity
  Nick:
    description: |
      Command to request a nickname change. There is not a 
      guarantee the server will accept the change.
    properties:
      id:
        enum:
          - nick
        required: true
      nick:
        type: string
        description: New nickname
        required: true
  Say:
    description: Send a chat message to the current world
    properties:
      id:
        enum:
          - say
        required: true
      msg:
        type: string
        description: The chat message to send 
        maxLength: 140
        required: true
  Avatar:
    description: Command to request an avatar change
    properties:
      id:
        enum:
          - avatar
        required: true
      src:
        type: string
        description: URL to the Avatar JSON
        required: true
  Move:
    description: |
      Send an encoded buffer of entity movement 
      data for the local player
    properties:
      id:
        enum:
          - move
      buffer:
        type: string
      x:
        type: integer
        description: |
          Final X coordinate of the entity after the buffer 
          has been processed. Used for validation and correction.
      y:
        type: integer
        description: |
          Final Y coordinate of the entity after the buffer 
          has been processed. Used for validation and correction.
      action:
        type: integer
        description: |
          Final action state of the entity after the buffer 
          has been processed. Used for validation and correction.
      direction:
        type: integer
        description: |
          Final direction state of the entity after the buffer 
          has been processed. Used for validation and correction.
```

### Server Messages
Network messages from a frojs-compliant server to the client.
```yaml
$schema: "http://json-schema.org/draft-04/schema#"
title: Network messages from a frojs-compliant server to the client.
definitions:
  TODO!