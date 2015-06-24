This is JSON-schema defining the structure of metadata associated with avatar images (spritesheets). All avatars loaded into the client are expected to have this associated metadata, describing the animation properties of the avatar.

## Schema
```yaml
$schema: "http://json-schema.org/draft-04/schema#"
id: '/frojs/avatar#'
description: |
  Metadata associated with an avatar image 
  (spritesheet). Required for all loaded avatars.
type: object
properties:
  id:
    type: string
    # TODO: What was ID for again? MyAvy support?
  url:
    type: string
    description: URL to the PNG image source (spritesheet)
  width:
    type: integer
    description: Frame width
    minimum: 1
  height:
    type: integer
    description: Frame height 
    minimum: 1
  keyframes:
    type: object
    description: |
      Keyframe data (frame indices, timing, and properties).
      Numerics in property names correspond to the number 
      locations on a standard keypad. (e.g. 2 is south, 8 is north, etc).
      Stop keyframe animations are played when the entity is idle, move
      keyframe animations are played when the entity is walking/running
      or there are no stop keyframes defined, and act keyframes are played
      when the entity performs a generic directional action.
    properties:
      move_2:
        $ref: '#/definitions/frameset'
      move_8:
        $ref: '#/definitions/frameset'
      move_4:
        $ref: '#/definitions/frameset'
      move_6:
        $ref: '#/definitions/frameset'
      stop_2:
        $ref: '#/definitions/frameset'
      stop_8:
        $ref: '#/definitions/frameset'
      stop_4:
        $ref: '#/definitions/frameset'
      stop_6:
        $ref: '#/definitions/frameset'
      act_2:
        $ref: '#/definitions/frameset'
      act_8:
        $ref: '#/definitions/frameset'
      act_4:
        $ref: '#/definitions/frameset'
      act_6:
        $ref: '#/definitions/frameset'
definitions:
  frameset:
    id: '#frameset'
    description: |
      A single animation frameset with source and display
      time information for each frame, as well as any additional
      properties (such as animation looping)
    type: object
    properties:
      loop:
        type: boolean
        description: |
          Whether this particular avatar frameset loops 
          once it completes the animation cycle
        required: true
      frames:
        type: array
        description: |
          Index and display time (in milliseconds) 
          for each frame of the avatar.
        items:
          type: integer
```

## Example
```javascript
{
    "id": "example",
    "url": "http://example.com/avatar.png",
    "width": 32,
    "height": 64,
    "keyframes": {
        "move_2": {
            "loop": true,
            "frames": [0, 1000, 1, 1000]
        },
        "move_8": {
            "loop": true,
            "frames": [3, 1000, 4, 1000]
        },
        "move_4": {
            "loop": true,
            "frames": [6, 1000, 7, 1000]
        },
        "move_6": {
            "loop": true,
            "frames": [9, 1000, 10, 1000]
        },
        "stop_2": {
            "loop": false,
            "frames": [2, 1]
        },
        "stop_8": {
            "loop": false,
            "frames": [5, 1]
        },
        "stop_4": {
            "loop": false,
            "frames": [7, 1]
        },
        "stop_6": {
            "loop": false,
            "frames": [10, 1]
        },
        "act_2": {
            "loop": false,
            "frames": [8, 1]
        }
    }
}
```