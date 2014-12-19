### Function

Creates an [Animation](https://github.com/gogoprog/gengine/wiki/Animation) object.

##### Synopsis

    animation = gengine.graphics.texture.create(name, description)

##### Arguments

Name | Type | Description
---- | ---- | -------------
name | string | The animation name
description | table | The description table

Description table parameters:

Name | Type | Description
---- | ---- | -------------
atlas | [Atlas](https://github.com/gogoprog/gengine/wiki/Atlas) | The atlas object,
frames | table | The frame index list (ex: { 0, 1, 2, 3 })
framerate | float | The framerate
loop | boolean | The looping behavior

##### Returns

An [Animation](https://github.com/gogoprog/gengine/wiki/Animation) object.
