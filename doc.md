Welcome to the canvas3d wiki!

# canvas class:
library for the canvas
#### new canvas(element, lwidth = 1, pwidth = 3, color = "#000", scale = 200, fcolor = "#000")
create a new canvas
- element = the canvas element
- lwidth = the width of the line
- pwidth = the width of the point
- color = the color of the line and point
- scale = the scale (zoom)
- fcolor = the color of the fill
```js
mycanvas = new canvas(document.querySelector("canvas"), 1, 3, "#F00", 200, "blue")
```

#### setpoint(point, r)
add a point on the canvas
- point = the coordinate of the point: [x, y]
- r = the radius of the point
```js
mycanvas.setpoint([0, 0])
mycanvas.setpoint([0, 0], 10)
```

#### setline(point1, point2)
add a line on the canvas
- point1 = the coordinate of the first point: [x, y]
- point2 = the coordinate of the second point: [x, y]
```js
mycanvas.setline([0, 0], [5, 10])
mycanvas.setline([0, 0], [-3, 25], 10)
```

#### setlines(points, fill = false)
add face or simple lines on the canvas
- points = the array of points: [[x, y], [x, y], ...]
- fill = if true, the line will be filled and create a face
```js
mycanvas.setlines([[0, 0], [5, 10], [-3, 25]])
mycanvas.setlines([[0, 0], [5, 10], [-3, 25]], true)
```

#### clear()
clear the canvas
```js
mycanvas.clear()
```

# camera class:
library for the perspective projection
#### new camera(d = 1000, x = 0, y = 0, z = 0, scale = 1)
- d = the distance of the camera
- x = the x coordinate of the camera
- y = the y coordinate of the camera
- z = the z coordinate of the camera
- scale = the scale (zoom)
```js
mycamera = new camera(1000, 0, -10, 0, 10)
```

#### rotate3d (point, angle, rotationpoint)
rotate the point around the rotationpoint
- point = the point to rotate
- angle = the angle of rotation
- rotationpoint = the point to rotate around
```js
mycamera.rotate3d([0, 1, 0], 90, [0, 0, 0])
```

#### point3d(point, d)
project the point on 2d canvas
- point = the point to project
- d = the distance of the camera
```js
mycamera.point3d([0, 1, 0], 1000)
```

#### getpoint(point)
get the point with all the modification (rotation and perspective)
- point = the point to get
```js
mycamera.getpoint([0, 1, 0])
```

# canvas3D class:
#### new canvas3D(element, d = 10, x = 0, y = 0, z = 0, s = 50)
create a new canvas3D
- element = the canvas element
- d = the distance of the camera
- x = the x coordinate of the camera
- y = the y coordinate of the camera
- z = the z coordinate of the camera
- s = the scale (zoom)
```js
mycanvas3D = new canvas3D(document.querySelector("canvas"), 10, 0, -10, 0, 50)
```

#### setpoint(point, r)
add a point on the canvas
- point = the coordinate of the point: [x, y, z]
- r = the radius of the point
```js
mycanvas3D.setpoint([0, 0, 0])
mycanvas3D.setpoint([0, 0, 0], 10)
```

#### setline(point1, point2)
add a line on the canvas
- point1 = the coordinate of the first point: [x, y, z]
- point2 = the coordinate of the second point: [x, y, z]
```js
mycanvas3D.setline([0, 0, 0], [5, 10, 0])
mycanvas3D.setline([0, 0, 0], [-3, 25, 0])
```

#### setlines(points, fill = false)
add face or simple lines on the canvas
- points = the array of points: [[x, y, z], [x, y, z], ...]
- fill = if true, the line will be filled and create a face
```js
mycanvas3D.setlines([[0, 0, 0], [5, 10, 0], [-3, 25, 0]])
mycanvas3D.setlines([[0, 0, 0], [5, 10, 0], [-3, 25, 0]], true)
```

#### clear()
clear the canvas
```js
mycanvas3D.clear()
```

# object class:
not complete