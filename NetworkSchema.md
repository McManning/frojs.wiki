This is a JSON-Schema file describing the structure of network messages transmitted between the client and a frojs-compliant server.

Network messages are simple JSON, transmitted over WebSockets. While we are not currently using [socket.io](http://socket.io/), it is expected to be ported to socket.io soon to avoid portability issues of directly talking to WebSockets. 

### [Server Messages](#server)
Network messages from a frojs-compliant server to the client.
```yaml
$schema: "http://json-schema.org/draft-04/schema#"
id: '/frojs/network/server#'
description: |
  Network messages from the client to a frojs-compliant server.
definitions:
  auth:
    description: |
      Authenticate with the server and send our initial 
      entity information.
    properties:
      token:
        type: string
        description: |
          Secret token between a world/entity provider service
          and the server to verify client identity.
      room:
        type: string
      name:
        type: string
        description: Displayed nickname for the client
      position:
        type: array
        description: |
          (x, y, z) set specifying desired entity coordinates.
        minItems: 3
        maxItems: 3
        items:
          type: integer
      direction:
        type: integer
      action:
        type: integer
      avatar:
        $ref: '/frojs/avatar#'
    required:
      - token
      - room
  join:
    description: |
      Request to join a specific room.
    properties:
      room:
        type: string
    required:
      - room
  name:
    description: |
      ...
    properties:
      name:
        type: string
    required:
      - name
  typing:
    description: |
      ...
  say:
    description: |
      ...
    properties:
      message:
        type: string
    required:
      - message
  move:
    description: |
      An encoded buffer of entity movement 
      data for a specific client. 
    properties:
      buffer:
        type: string
        description: |
          Encoded movement buffer.
      position:
        type: array
        description: |
          Final (x, y, z) coordinates after  the buffer has 
          been processed. Used for validation and correction. 
        minItems: 3
        maxItems: 3
        items:
          type: integer
      direction:
        type: integer
        description: |
          Final direction of the entity after the buffer has 
          been processed. Used for validation and correction.
      action:
        type: integer
        description: |
          Final action of the entity after the buffer has 
          been processed. Used for validation and correction.
    required:
      - buffer
      - position
      - direction
      - action
  avatar:
    description: |
      ...
    properties:
      metadata:
        $ref: '/frojs/avatar#'
    required:
      - metadata
```

### [Client Messages](#client)
Network messages from the client to a frojs-compliant server.
```yaml
$schema: "http://json-schema.org/draft-04/schema#"
id: '/frojs/network/client#'
description: |
  Network messages from a frojs-compliant server to clients.
definitions:
  error:
    description: |
      ...
    properties:
      responseTo:
        type: string
        description: Message ID that triggered the error.
      message:
        type: string
      developerMessage:
        type: string
    required:
      - responseTo
      - message
      - developerMessage
  auth:
    description: |
      ...
    properties:
      id:
        type: string
      room:
        type: string
    required:
      - id
      - room
  join:
    description: |
      Add a new entity representing a remote client 
      to the current room.
    properties:
      id:
        type: string
        description: Unique client connection ID
      name:
        type: string
      position:
        type: array
        description: |
          (x, y, z) set specifying desired entity coordinates.
        minItems: 3
        maxItems: 3
        items:
          type: integer
      direction:
        type: integer
      action:
        type: integer
      avatar:
        $ref: '/frojs/avatar#'
    required:
      - id
      - name
      - position
      - direction
      - action
      - avatar
  name:
    description: |
      ...
    properties:
      id:
        type: string
      name: 
        type: string
    required:
      - id
      - name
  typing:
    description: |
      ...
    properties:
      id:
        type: string
    required:
      - id
  say:
    description: |
      ...
    properties:
      id:
        type: string
      message:
        type: string
    required:
      - id
      - message
  move:
    description: |
      ...
    properties:
      id:
        type: string
      buffer:
        type: string
      position:
        type: array
        description: |
          (x, y, z) set specifying desired entity coordinates.
        minItems: 3
        maxItems: 3
        items:
          type: integer
      direction:
        type: integer
      action:
        type: integer
    required:
      - id
      - buffer
      - position
      - direction
      - action
  avatar:
    description: |
      ...
    properties:
      id:
        type: string
      metadata:
        $ref: '/frojs/avatar#'
    required:
      - id
      - metadata
  leave:
    description: |
      ...
    properties:
      id:
        type: string
    required:
      - id
```