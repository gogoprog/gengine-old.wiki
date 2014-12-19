### Function

Creates an [Atlas](https://github.com/gogoprog/gengine/wiki/Atlas) object.

##### Synopsis

    atlas = gengine.graphics.atlas.create(name, texture, cellList)

or

    atlas = gengine.graphics.atlas.create(name, texture, columns, rows)

##### Arguments

Name | Type | Description
---- | ---- | -------------
name | string | The atlas name
texture | [Texture](https://github.com/gogoprog/gengine/wiki/Texture) | The related texture object
columns | integer | The amount of columns
rows | integer | The amount of rows
cellList | table | A list of [vector4](https://github.com/gogoprog/gengine/wiki/vector4)(x, y, width, height)

##### Returns

An [Atlas](https://github.com/gogoprog/gengine/wiki/Atlas) object.
