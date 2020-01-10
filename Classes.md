Purifier has:
- modes, example: auto, night, favorite (can have various modes according of type/kind/ purifier)
- speed, which can be described by: level, percentage of maximum, etc. (as above)
- given performance
- sensor, we can read data like pollution rate, humidity, temperature etc. (it depends on kind/type)


Class, which can handle purifier:
- read sernsors
- change speed
- additional things, specified by king/type of purifier
- Uses to that, some kind adapter of library, which "can send requests and receive responses from purifier"
- adapter is purifier type specific