Adds a box or a circle collider to the entity.

##### Parameters

Name | Type | Description
---- | ---- | -------------
type | string | "dynamic", "static" or "kinematic"
extent | [vector2](https://github.com/gogoprog/gengine/wiki/vector2) | Set shape as box using the given extent
radius | float | Set shape as circle using the given radius
density | float | Fixture density
restitution | float | Fixture restitution
friction | float | Fixture friction
linearDamping | float | Body linear damping
angularDamping | float | Body angular damping
fixedRotation | boolean | Set if body has fixed rotation
bullet | boolean | Set if body is a bullet
sensor | boolean | Set if fixture is a sensor
world | integer | World index (has to be set before insert)

##### Functions

 * [applyAngularImpulse](https://github.com/gogoprog/gengine/wiki/ComponentPhysic.applyAngularImpulse)(...)
 * [applyForce](https://github.com/gogoprog/gengine/wiki/ComponentPhysic.applyForce)(...)
 * [applyForceToCenter](https://github.com/gogoprog/gengine/wiki/ComponentPhysic.applyForceToCenter)(...)
 * [applyLinearImpulse](https://github.com/gogoprog/gengine/wiki/ComponentPhysic.applyLinearImpulse)(...)
 * [applyTorque](https://github.com/gogoprog/gengine/wiki/ComponentPhysic.applyTorque)(...)
