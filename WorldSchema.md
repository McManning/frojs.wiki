# World Schema
This is JSON-Schema defining the JSON data expected when loading in a new world. This allows flexibility in defining what the world looks like (entities), whether the world is connected to an online server, and what the player themselves is defined as (name, avatar, etc).

This schema is subject to change, as it still needs to be simplified/standardized further.

```yaml
$schema: "http://json-schema.org/draft-04/schema#"
title: World Data
description: |
  frojs world data schema, defining the structure of the JSON data 
  that constructs a frojs world, complete with entities, network 
  information, and player information. 
type: object
properties:
  id:
    type: string
    required: true
  background:
    type: array
    description: Background RGBA color rendered under entities
    minItems: 4
    maxItems: 4
    items:
      type: integer
      minimum: 0
      maximum: 255
  bounds:
    type: array
    description: Global world bounding box.
    # TODO: Define box order (top left, bottom right, etc)
    minItems: 4
    maxItems: 4
    items:
      type: integer
  network:
    type: object
    properties:
      token:
        type: string
        required: true
      username:
        type: string
        required: true
      nick:
        type: string
        required: true
      channel:
        type: string
        required: true
  player: 
    required: true
    $ref: "#/definitions/Entity.Actor"
  templates:
    type: array
    description: |
      Entity templates. These define base entity properties
      that are then applied to entity instances and overridden
      by specific world entities. For example, a generic "tree"
      prop entity can be defined as a template, and each instance
      simply define that it is using that "tree" prop and (x,y,z)
      coordinates for placement. 
    items:
      type: object
      anyOf: 
        - 
          $ref: "#/definitions/Entity.Prop"
        - 
          $ref: "#/definitions/Entity.Actor"
        -
          $ref: "#/definitions/Entity.Sound"
  entities:
    type: array
    description: |
      Unique instances of entities (props, actors, sounds, etc) 
      present within the world. Unique entities may inherit properties
      from templates to avoid repetition. 
    required: true
    items:
      type: object
      anyOf: 
        - 
          $ref: "#/definitions/Entity.Prop"
        - 
          $ref: "#/definitions/Entity.Actor"
        -
          $ref: "#/definitions/Entity.Sound"
definitions:
  Avatar:
    type: object
    properties:
      id:
        type: string
        required: true
        # TODO: What was ID for again? MyAvy support?
        required: true
      width:
        type: integer
        description: Frame width
        minimum: 0
        maximum: 128
        # TODO: Redefine these dimension limits
        required: true
      height:
        type: integer
        description: Frame height 
        minimum: 0
        maximum: 128
        # TODO: Redefine these dimension limits
        required: true
      url:
        type: string
        description: URL to the PNG image source
        required: true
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
        required: true
        properties:
          move_2:
            $ref: '#/definitions/Avatar.Frameset'
          move_8:
            $ref: '#/definitions/Avatar.Frameset'
          move_4:
            $ref: '#/definitions/Avatar.Frameset'
          move_6:
            $ref: '#/definitions/Avatar.Frameset'
          stop_2:
            $ref: '#/definitions/Avatar.Frameset'
          stop_8:
            $ref: '#/definitions/Avatar.Frameset'
          stop_4:
            $ref: '#/definitions/Avatar.Frameset'
          stop_6:
            $ref: '#/definitions/Avatar.Frameset'
          act_2:
            $ref: '#/definitions/Avatar.Frameset'
          act_8:
            $ref: '#/definitions/Avatar.Frameset'
          act_4:
            $ref: '#/definitions/Avatar.Frameset'
          act_6:
            $ref: '#/definitions/Avatar.Frameset'
  Avatar.Frameset:
    type: object
    description: |
      A single animation frameset with source and display
      time information for each frame, as well as any additional
      properties (such as animation looping)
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
  Entity.Actor:
    type: object
    description: |
      An actor (local player, remote player, NPC) displayed using an Avatar.
    properties:
      id:
        type: string
        description: Unique entity ID 
      type:
        type: string
        enum:
          - player
          - npc
          - remotePlayer
      nick:
        type: string
        description: Displayed name of the actor
      avatar:
        $ref: "#/definitions/Avatar"
      action:
        type: integer
        required: true
        minimum: 0
        maximum: 3
        # TODO: Swap to an enum; [IDLE, MOVE, SIT, JUMP]
      direction:
        type: integer
        required: true
        minimum: 0
        maximum: 10
        # TODO: Swap to an enum; [NONE, NORTH, EAST, ... SOUTHWEST]
      x:
        type: number
        description: |
          X position, in pixels
        required: true
      y:
        type: number
        description: |
          Y position, in pixels
        required: true
      z:
        type: number
        description: |
          Forced draw order (those with lower z positions are drawn first)
        required: true
  Entity.Prop:
    type: object
    description: "A static prop in the world (trees, couches, bookshelves)"
    properties:
      id:
        type: string
        description: Unique entity ID 
      type:
        type: string
        enum:
          - prop
      template:
        type: string
        description: "Template ID used by this entity, if applicable."
      x:
        type: number
        description: |
          X position, in pixels
        required: true
      y:
        type: number
        description: |
          Y position, in pixels
        required: true
      z:
        type: number
        description: |
          Forced draw order (those with lower z positions are drawn first)
        required: true
      d:
        type: integer
        description: Prop depth. 
        # TODO: What was depth used for? That mixed-layer rendering stuff?
      w:
        type: integer
        description: Displayed prop image and bounding box width.
      h:
        type: integer
        description: Displayed prop image and bounding box height.
      collisions:
        type: array
        description: |
          Collision data as an array of rectangles 
          relative to the entity's position.
        items:
          type: number
      offset_x:
        type: number
        description: |
          X offset (in pixels) of our rendered entity and
          bounding box from it's current position.
      offset_y:
        type: number
        description: |
          Y offset (in pixels) of our rendered entity and
          bounding box from it's current position.
      delay:
        type: number
        description: |
          If defined, the prop is animated and this defines the 
          display time (in milliseconds) of each frame. Unlike
          avatars, prop animation is simple where each frame has the
          same display time, and it simply iterates through the source
          image as one large keyframe.
      image:
        type: string
        description: Source image URL 
  Entity.Sound:
    type: object
    description: An SFX or ambient audio sample in the world
    properties:
      positional:
        type: boolean
        description: "Whether this sound clip is positional, or global"
      loop:
        type: boolean
      autoplay:
        type: boolean
      ambient:
        type: boolean
        description: |
          Whether this sound clip is defined as ambient audio. Sound
          that is ambient is mixed and volume controlled on a separate 
          channel than SFX
      volume:
        type: integer
        description: "Base volume of the sound clip, in percentage"
        minimum: 0
        maximum: 100
      x:
        type: integer
        description: "X position (in pixels) of the sound, if positional"
      y:
        type: integer
        description: "Y position (in pixels) of the sound, if positional"
      sound:
        type: object
        description: Audio source data
        properties:
          id: 
            type: string
            description: Unique resource ID for the sound clip
          url:
            type: string
            description: Source URL for the sound clip
```