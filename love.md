# Functions
## love.getVersion
Gets the current running version of WiiLÖVE.

`major, minor, patch = love.getVersion()`

* `number major`
  * The major version of WiiLÖVE.
* `number minor`
  * The minor version of WiiLÖVE.
* `number patch`
  * The patch version of WiiLÖVE.

# Callbacks
## love.wiimoteconnected
Called when a Wiimote is connected.

`love.wiimoteconnected(wiimote)`

* `Wiimote wiimote`
  * The newly connected Wiimote.

## love.wiimotedisconnected
Called when a Wiimote is disconnected.

`love.wiimoteconnected(wiimote)`

* `Wiimote wiimote`
  * The now-disconnected Wiimote.