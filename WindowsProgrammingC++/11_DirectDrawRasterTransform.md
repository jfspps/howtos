---
title: DirectDraw - Rasterisation and 2D Transformations
nav_order: 11
parent: Windows Programming in C++
---

# DirectDraw - Rasterisation and 2D Transformations

This article outlines the topics of rasterisation and 2D transformations:

+ Drawing and clipping lines
+ Drawing wireframe polygons
+ 2D transformations
  - Translations
  - Rotations
  - Scaling
+ Transformations with matrices
  - Translations
  - Scaling
  - Rotations
+ Solid filled polygons
+ Triangulating quadrilaterals
+ Polygon collision detection
+ Timing and synchronisation
+ Scrolling and panning

## Drawing lines with Bresenham's Algorithm

_Rasterisation_ in this context is the process of taking a vector based description of a geometric entity and filling (plotting) pixels from one point to another that most closely fit to the real line. This definition is also extended to other primitives, including triangles (or polygons in general).

Drawing lines on a grid will almost always involve approximations. A line will almost certainly not cross pixels exactly, it may cross two or more, and then comes the questions how or which pixels should be part of the rasterised line.

![](./MSVC2005/bresenhams_line_drawing_algorithm.jpg)

Taking the equation to a straight line $$y = mx + c$$ (where _x_ and _y_ are integers), one can draw a line by

1. determining the gradient $$m = \frac{y_{f} - y_{0}}{x_{f} - x_{0}}$$
2. plot the initial point at $$(x_{0}, y_{0})$$
3. advance x by 1 unit and then determine y from the gradient $$m = \frac{y - y_{0}}{x - x_{0}}$$
4. repeat until all values of (x, y) until done at $$(x_{f}, y_{f})$$

The problem with this approach is that the rasterised line will likely contain gaps, particularly if the line is steep. Calculating values of y for smaller changes to x won't always work, particularly for very steep gradients.

The gradient of the line will ultimately determine the approach taken to prevent gaps appearing. If the gradient is greater than one then evidently all rows (y) must have one pixel drawn; similarly, if the gradient is less than one then all columns (x) must be assigned a pixel. 

To get around this problem, the process of pixel selection can be handled by _Bresenham's algorithm_. This attempts to select a point (on the rasterised line) that lies closest to the true line. All rasterised points discussed here will be integer based.

A _decision term_ (also referred to as the _error term_) `decision` is devised to constantly track the closeness of the rasterised line to the true line. It is constantly updated based on the previously plotted point.

Following the method below, a shallow gradient will have `decision = 2*dy - dx` (where `dx` and `dy` being the respective differences of the endpoints), which is likely to be negative. For each computation, `decision` is always increased by `2*dy`. Then the following evaluation is carried out:

+ If `decision` becomes greater than or equal to zero then decrease by `2*dy` (so overall no change to `decision`) and move video buffer position to the next viewport row of pixels
+ If `decision` is still negative, continue drawing on the existing row of pixels

Notice, for such shallow gradients that the algorithm only moves to the next row of viewport pixels when necessary. It renders pixels for every column of the viewport i.e. no missing gaps along the x-axis.

A steep gradient will have `decision = 2*dx - dy` and follows an analogous procedure.

```cpp
/*
*Draws a line between two endpoints at (x0, y0) and (xf, yf), 8-bit mode only
*/
int drawLine8bit(int x0, int y0, int xf, int yf, 
				 UCHAR colour, UCHAR *videoBuffer, int lpitch){

	int dx,   // difference in x's
		dy,   // difference in y's
		dx2,  // equals (dx*2), used to calc. error
		dy2,  // equals (dy*2), used to calc. error
		xInc, // no. of pixels to move along x-axis
	    yInc, // no. of pixels to move along y-axis
		decision, // decision variable
		index; // used for looping

	// pre-compute first pixel address in video buffer
	videoBuffer = videoBuffer + x0 + y0*lpitch;

	// compute horizontal and vertical deltas
	dx = xf - x0;
	dy = yf - y0;

	// test which direction the line is going in 
	// and then expect x to change by one unit
	if (dx >= 0){
		xInc = 1;
	} else if (dx < 0) {
		xInc = -1;
		dx = -dx; // need absolute value
	} else {
		dx = 0;
	}

	// test which direction the line is going in 
	// and then expect y to change by one scan line (pitch)
	if (dy >= 0){
		yInc = lpitch;
	} else if (dy < 0) {
		yInc = -lpitch;
		dy = -dy;  // need absolute value
	} else {
		dy = 0;
	}

	// prep
	dx2 = dx << 1;
	dy2 = dy << 1;


	if (dx > dy){
		// |m| < 1, eventually we will 
		// move one unit along the x-axis;
		// ignore the else block, this will never run
		// in this case

		// initialise, then update decision in y
		decision = dy2 - dx;
		
		// draw the line
		for (index = 0; index <= dx; index++){
			// plot pixel
			*videoBuffer = colour;
			
			if (decision >= 0){
				// ready to move pointer to next row (y);
				// bring back decision and test again later
				decision -= dx2;
				videoBuffer += yInc;
			}
			
			decision += dy2;
			
			// move to the next column (x)
			videoBuffer += xInc;
		}
	} else {
		// |m| >= 1, eventually we will 
		// move one unit along the y-axis;
		// ignore the if block, that will never run
		// in this case
		decision = dx2 - dy;
		
		// draw the line
		for (index = 0; index <= dy; index++){
			// set the pixel
			*videoBuffer = colour;
			
			// test if error overflowed
			if (decision >= 0){
				// ready to move pointer to next column (x);
				// bring back decision and test again later
				decision -= dy2;
				videoBuffer += xInc;
			}
			
			decision += dx2;
			
			// move to the next row (y)
			videoBuffer += yInc;
		}
	}

	// return success
	return(1);
}
```

It's possible to optimise the above algorithm in a number of ways:

+ ignore functions of lines e.g. `y = x`, `y = constant` or `x = constant`, these do not require Bresenham's algorithm
+ for straight line functions, rasterise up to the midpoint and then copy the line after the midpoint
+ if possible, identify a set of points (parts of the rasterised line) that resemble a constant function (as a _run_) that could be handled without Bresenham's algorithm (this optimisation yields the _Run-Slicing_ algorithm)
+ consider applying the _Symmetric Double-Step_ algorithm: this recognises that for every two points, a line segment can only be composed of one of four 3x3 patterns (below), or a 90 degree rotated version of the pattern. The algorithm looks at the decision (or error) term to decide which pattern to render before continuing along the line and is generally much quicker than Bresenham's algorithm.

![](MSVC2005/symmetric_double_step.png)

## Clipping in 2D

Clipping bitmaps is achieved by overlapping the bitmap's bounding rectangle with the viewport's rectangle. The intersection of both rectangles would be the area to blit.

Clipping lines is (computationally) relatively more difficult to do. Given a clipping rectangle and a line, one will need a clipping filter to identify where the line(s) intersect with the clipping rectangle boundaries.

Overall, the clipping process checks:

a. if a line segment (i.e. both endpoints) lies completely within the clipping rectangle
b. if a line segment lies completely outside the clipping rectangle
c. otherwise perform intersection calculations with one or more clipping boundaries

Before outlining line clipping, we review a few basic mathematical prerequisites.

### Finding the intersection of two lines using point-slope form

![](MSVC2005/line_intersection.png)

Using the point-slope form of the equation to a line:

$$
y - y_{0} = m(x - x_{0})
$$

We have the point of intersection (x, y) for lines that have segments `p0` and `p1` with gradients `m0` and `mq` respectively:

$$
y_{1} - y_{0} = m0(x_{1} - x_{0}) \\
y_{3} - y_{2} = m1(x_{3} - x_{2})
$$

Or for any point along each line with, for example:

$$
y - y_{0} = m_{0}(x - x_{0}) \\
y - y_{2} = m_{1}(x - x_{2})
$$

Solving for a point of intesection at (x, y):

$$
x = \frac{-m_{0}x_{2}}{m_{1} - m_{0}} + m_{0}(y_{2} - y_{0}) + x_{0}
$$

$$
y = \frac{m_{0}y_{0} - m_{1}y_{2} + x_{2} - x_{0}}{m_{0} - m_{1}}
$$

Note from above that if both lines are parallel, then `|m1| = |m0|` and they cannot intersect. The above
equations would yield zero as denominators.

#### Finding the intercept of a line using the general form

Using the general form of the equation to a line:

$$
ax + by = c
$$

Or for some other value of `c` as:

$$
ax + by + c = 0
$$

Taking the above point-slope form and equating coefficients `a`, `b` and `c` in terms of the gradients `m`, and an intercept at `x = 0`, we
have:

$$
y - y_{0} = m(x - x_{0}) \\
y - y_{0} = mx - mx_{0}
$$

Then we have the general form for the line:

$$
-mx + y = y_{0} - mx_{0} \\
$$

Then as:

$$
mx - y = mx_{0} - y_{0}
$$

The intercept is $mx_{0} - y_{0}$.

#### Finding the intersection of two lines in Matrix form

Two lines in general form can be expressed as a matrix.

$$
a_{1}x + b_{1}y = c_{1} \\
a_{2}x + b_{2}y = c_{2}
$$

The matrix is given by: __Ax__ = __Y__, with __A__:

__A__ = 
$$
\begin{bmatrix}
a1 & b1 \\
a2 & b2
\end{bmatrix}
$$

and __x__ = 

$$
\begin{bmatrix}
x \\
y
\end{bmatrix}
$$

and finally __Y__ =

$$
\begin{bmatrix}
c1 \\
c2
\end{bmatrix}
$$

To solve for the intersection at (x, y) one can use determinants:

$$
x = \frac{det(A1)}{det(A)}
$$

$$
y = \frac{det(A2)}{det(A)}
$$

The matrices A1 (in y) and A2 (in x) are defined here as:

__A1__ =
$$
\begin{bmatrix}
c1 & b1 \\
c2 & b2
\end{bmatrix}
$$

__A2__ = 
$$
\begin{bmatrix}
a1 & c1 \\
a2 & c2
\end{bmatrix}
$$

The determinant (a scalar) for a 2x2 matrix for e.g. A1 and A2 are

$$
det(A1) = c_{1}b_{2} - b_{1}c_{2} \\
det(A2) = a_{1}c_{2} - c_{1}a_{2}
$$

Then knowing 

$$
det(A) = a_{1}b_{2} - b_{1}a_{2}
$$

Then the solutions are

$$
x = \frac{c_{1}b_{2} - b_{1}c_{2}}{a_{1}b_{2} - b_{1}a_{2}} 
$$

$$
y = \frac{a_{1}c_{2} - c_{1}c_{2}}{a_{1}b_{2} - b_{1}a_{2}} 
$$

### Clipping lines with the Cohen-Sutherland Algorithm

To reiterate, an clipping algorithm needs to determine:

a. if a line segment (i.e. both endpoints) lies completely within the clipping rectangle
b. if a line segment lies completely outside the clipping rectangle
c. otherwise perform intersection calculations with one or more clipping boundaries

To reduce unnecessary calculations, the _Cohen-Sutherland Algorithm_ breaks up the task by defining sectors external to the clipping region. Any line segments or parts of line segments located in these sectors are omitted from the viewport.

![](MSVC2005/cohen_sutherland.png)

Each distinct sector is typically given a clip code so as to determine quickly what clipping is required.

The complete function `clipLine()` is given below. Taking a couple of examples, for the endpoint (x1, y1) found to reside in Clip code NORTH and SOUTH:

![](MSVC2005/cohen_sutherland_2.png)


```cpp
case CLIP_CODE_N:
  {
    // deduced: y1 > maxClipY

    // make sure y1 does not exceed upper limit
    y1Clipped = maxClipY;

    // offset x accordingly
    x1Clipped = x1 + 0.5 + (maxClipY-y1)*(x2-x1)/(y2-y1);
  } break;
```

> __In all examples shown in this section__, the addition of 0.5 to the clipped coordinates is an additional term that is meant to address truncation at the endpoints. During `float` to `int` conversions, coordinates will in many cases be truncated (values greater than e.g. 4.5 are rounded to 4 on conversion). Without it, some polygons may appear slightly smaller or not fully characterised, so adding 0.5 is meant to be a compromise.

The complete function:

```cpp
/*
* Clips a line by updating the endpoints (x1, y1) and (x2, y2)
*/
int clipLine(int &x1, int &y1, int &x2, int &y2){

	// internal clipping codes
	#define CLIP_CODE_C  0x0000 // completely in clipping region
	#define CLIP_CODE_N  0x0008 // crosses top edge (bits 1000)
	#define CLIP_CODE_S  0x0004 // crosses bottom edge (bits 0100)
	#define CLIP_CODE_E  0x0002 // crosses right edge (bits 0010)
	#define CLIP_CODE_W  0x0001 // crosses left edge (bits 0001)

	#define CLIP_CODE_NE 0x000a // bits 1010
	#define CLIP_CODE_SE 0x0006 // bits 0110
	#define CLIP_CODE_NW 0x0009 // bits 1001
	#define CLIP_CODE_SW 0x0005 // bits 0101

	// this function updates the passed coords;
	// store them here temporarily and update
	// at the end if all OK
	int x1Clipped = x1, 
		y1Clipped = y1, 
		x2Clipped = x2, 
		y2Clipped = y2;

	// points 1 and 2 clip codes
	int p1_code = 0, 
		p2_code = 0;

	// determine codes for p1 and p2
	if (y1 < minClipY)
		p1_code |= CLIP_CODE_S;
	else
	if (y1 > maxClipY)
		p1_code |= CLIP_CODE_N;

	if (x1 < minClipX)
		p1_code |= CLIP_CODE_W;
	else
	if (x1 > maxClipX)
		p1_code |= CLIP_CODE_E;

	if (y2 < minClipY)
		p2_code |= CLIP_CODE_S;
	else
	if (y2 > maxClipY)
		p2_code |= CLIP_CODE_N;

	if (x2 < minClipX)
		p2_code |= CLIP_CODE_W;
	else
	if (x2 > maxClipX)
		p2_code |= CLIP_CODE_E;

	// try and trivially reject
	if ((p1_code & p2_code)) 
		return(0);

	// test for totally visible, if so leave points untouched
	if (p1_code == 0 && p2_code == 0)
		return(1);

	// determine end clip point for p1
	switch(p1_code){
		case CLIP_CODE_C: 
			break;

		case CLIP_CODE_N:
			{
				y1Clipped = maxClipY;
				x1Clipped = x1 + 0.5 + 
				  (maxClipY-y1)*(x2-x1)/(y2-y1);
			} break;

		case CLIP_CODE_S:
			{
				y1Clipped = minClipY;
				x1Clipped = x1 + 0.5 + 
				  (minClipY-y1)*(x2-x1)/(y2-y1);
			} break;

		case CLIP_CODE_W:
			{
				x1Clipped = minClipX;
				y1Clipped = y1 + 0.5 + 
				  (minClipX-x1)*(y2-y1)/(x2-x1);
			} break;

		case CLIP_CODE_E:
			{
				x1Clipped = maxClipX;
				y1Clipped = y1 + 0.5 + 
				  (maxClipX-x1)*(y2-y1)/(x2-x1);
			} break;

		// these cases are more complex, must compute 2 intersections
		case CLIP_CODE_NE:
			{
				// north hline intersection
				y1Clipped = maxClipY;
				x1Clipped = x1 + 0.5 + 
				  (maxClipY-y1)*(x2-x1)/(y2-y1);

				// test if intersection is valid
				if (x1Clipped < minClipX || x1Clipped > maxClipX){
					// east vline intersection
					x1Clipped = maxClipX;
					y1Clipped = y1 + 0.5 + 
					  (maxClipX-x1)*(y2-y1)/(x2-x1);
				}
			} break;

		case CLIP_CODE_SE:
			{
				// south hline intersection
				y1Clipped = minClipY;
				x1Clipped = x1 + 0.5 + 
				  (minClipY-y1)*(x2-x1)/(y2-y1);
				
				// test if intersection is valid
				if (x1Clipped < minClipX || x1Clipped > maxClipX){
					// east vline intersection
					x1Clipped = maxClipX;
					y1Clipped = y1 + 0.5 + 
					  (maxClipX-x1)*(y2-y1)/(x2-x1);
				}
			} break;
		 
		case CLIP_CODE_NW:
			{
				// north hline intersection
				y1Clipped = maxClipY;
				x1Clipped = x1 + 0.5 + 
				  (maxClipY-y1)*(x2-x1)/(y2-y1);
				
				// test if intersection is valid
				if (x1Clipped < minClipX || x1Clipped > maxClipX){
					x1Clipped = minClipX;
					y1Clipped = y1 + 0.5 + 
					  (minClipX-x1)*(y2-y1)/(x2-x1);	
				}
			} break;
		
		case CLIP_CODE_SW:
			{
				// south hline intersection
				y1Clipped = minClipY;
				x1Clipped = x1 + 0.5 + 
				  (minClipY-y1)*(x2-x1)/(y2-y1);
				
				// test if intersection is valid
				if (x1Clipped < minClipX || x1Clipped > maxClipX){
					x1Clipped = minClipX;
					y1Clipped = y1 + 0.5 + 
					  (minClipX-x1)*(y2-y1)/(x2-x1);
				}
			} break;
		
		default:break;
	}

	// determine clip point for p2
	switch(p2_code){
		case CLIP_CODE_C: break;

		case CLIP_CODE_N:
			{
				y2Clipped = maxClipY;
				x2Clipped = x2 + (maxClipY-y2)*(x1-x2)/(y1-y2);
			} break;
		
		case CLIP_CODE_S:
			{
				y2Clipped = minClipY;
				x2Clipped = x2 + (minClipY-y2)*(x1-x2)/(y1-y2);
			} break;
		
		case CLIP_CODE_W:
			{
				x2Clipped = minClipX;
				y2Clipped = y2 + (minClipX-x2)*(y1-y2)/(x1-x2);
			} break;
		
		case CLIP_CODE_E:
			{
				x2Clipped = maxClipX;
				y2Clipped = y2 + (maxClipX-x2)*(y1-y2)/(x1-x2);
			} break;
			
		// these cases are more complex, must compute 2 intersections
		case CLIP_CODE_NE:
			{
				// north hline intersection
				y2Clipped = maxClipY;
				x2Clipped = x2 + 0.5 + 
				  (maxClipY-y2)*(x1-x2)/(y1-y2);
				
				// test if intersection is valid
				if (x2Clipped < minClipX || x2Clipped > maxClipX){
					// east vline intersection
					x2Clipped = maxClipX;
					y2Clipped = y2 + 0.5 + 
					  (maxClipX-x2)*(y1-y2)/(x1-x2);
				}
			} break;
		
		case CLIP_CODE_SE:
			{
				// south hline intersection
				y2Clipped = minClipY;
				x2Clipped = x2 + 0.5 + 
				  (minClipY-y2)*(x1-x2)/(y1-y2);
				
				// test if intersection is valid
				if (x2Clipped < minClipX || x2Clipped > maxClipX){
					// east vline intersection
					x2Clipped = maxClipX;
					y2Clipped = y2 + 0.5 + 
					  (maxClipX-x2)*(y1-y2)/(x1-x2);
				}
			} break;
		
		case CLIP_CODE_NW:
			{
				// north hline intersection
				y2Clipped = maxClipY;
				x2Clipped = x2 + 0.5 + 
				  (maxClipY-y2)*(x1-x2)/(y1-y2);
				
				// test if intersection is valid
				if (x2Clipped < minClipX || x2Clipped > maxClipX){
					x2Clipped = minClipX;
					y2Clipped = y2 + 0.5 + 
					  (minClipX-x2)*(y1-y2)/(x1-x2);
				}
			} break;
		
		case CLIP_CODE_SW:
			{
				// south hline intersection
				y2Clipped = minClipY;
				x2Clipped = x2 + 0.5 + 
				  (minClipY-y2)*(x1-x2)/(y1-y2);
				
				// test if intersection is valid
				if (x2Clipped < minClipX || x2Clipped > maxClipX)
				{
					x2Clipped = minClipX;
					y2Clipped = y2 + 0.5 + 
					  (minClipX-x2)*(y1-y2)/(x1-x2);
				}
			} break;
		
		default:break;
	}

	// do bounds check
	if ((x1Clipped < minClipX) || (x1Clipped > maxClipX) ||
		(y1Clipped < minClipY) || (y1Clipped > maxClipY) ||
		(x2Clipped < minClipX) || (x2Clipped > maxClipX) ||
		(y2Clipped < minClipY) || (y2Clipped > maxClipY) ){
			return(0);
	} 

	// update coords
	x1 = x1Clipped;
	y1 = y1Clipped;
	x2 = x2Clipped;
	y2 = y2Clipped;

	return(1);
}
```

## Wireframe polygons

Wireframe polygons are polygons that are not filled, or are hollowed. Polygons consist of three or more points (vertices) each joined by an edge, and are always closed. Polygons can be _concave_ (there exists a connecting line between two edges where the line falls outside the polygon) and _convex_ (in short, are not concave).

Polygons will not always have a fixed point count, so the data structure that stores polygons will utilise the heap to a degree. Each vertex can be represented by a structure:

```cpp
typedef struct VERTEX2DI_TYP {
	int x, y;
} VERTEX2DI, *VERTEX2DI_PTR;
```

Each vertex is stored in a array of type `VERTEX2DI_TYP`, in another structure:

```cpp
typedef struct POLYGON2DI_TYP {
	int state;
	int numVerts;
	int x0, y0;
	int xv, yv;
	DWORD colour;
	VERTEX2DI *vList;
} POLYGON2DI, *POLYGON2DI_PTR;
```

The naming convention `2DI` emphasises `int` (x, y). This is fine for now but will be updated to support `float` (x, y) as `2DF`, to maintain some level of accuracy during transformations (demonstrated later).

The order in which each vertex is initialised clearly matters, since the action to draw a polygon will follow the sequence in the array and define the shape. In this article, it can be seen that vertices are listed in a clockwise manner.

To initialise e.g. a triangle:

```cpp
POLYGON2DI triangle;

triangle.state = 1; // e.g. enabled/viewable
triangle.numVerts = 3;
triangle.x0 = 100; // central position
triangle.y0 = 100;
triangle.xv = 0; // initial velocity
triangle.yv = 0;
triangle.colour = 50; // assuming 8-bit, colour index 50
triangle.vList = new VERTEX2DI[triangle.numVerts];
```

The central point (x0, y0) tends to be used to translate the polygon _en masse_, preserving the
relative position of the vertices. The _local coordinates_ are coordinates relative to the central point 
and each vertex is normally described as local coordinates. A polygon is transformed via _global coordinates_ (discussed later).

Drawing a polygon is an extension of drawing lines and is given below:

```cpp
int draw2DIPolygon8Bit(POLYGON2DI_PTR polygon, UCHAR *videoBuffer, int lPitch){
	if (polygon->state){
		int index;
		for (index = 0; index < polygon->numVerts - 1; index++){
			drawClipLine8bit(
				// first endpoint
				polygon->vList[index].x + polygon->x0,
				polygon->vList[index].y + polygon->y0,
				// next endpoint
				polygon->vList[index + 1].x + polygon->x0,
				polygon->vList[index + 1].y + polygon->y0,
				polygon->colour,
				videoBuffer,
				lPitch);
		}

		// close the polygon
		drawClipLine8bit(
				// first endpoint
				polygon->vList[0].x + polygon->x0,
				polygon->vList[0].y + polygon->y0,
				// next endpoint
				polygon->vList[index].x + polygon->x0,
				polygon->vList[index].y + polygon->y0,
				polygon->colour,
				videoBuffer,
				lPitch);

		return(1);
	}

	return(0);
}
```

## Transformations

### Translation

A _translation_ is about moving an object from one point to another. The global coordinates assume the origin is at the top-left corner of the viewport. It then follows that the translation by `(dx, dy)` to give the new global coordinates `(xt, yt)` is:

$$
xt = x + dx; \\
yt = y + dy;
$$

A translation to a position to the lower-right would require `dx > 0` and `dy > 0`. Similarly, a translation to the lower-left position would require `dx < 0` and `dy > 0`.

```cpp
int translatePolygon2D(POLYGON2D_PTR polygon, int dx, int dy){
	if (!polygon){
		return (0);
	}

	polygon->x0 += dx;
	polygon->y0 += dy;

	return(1);
}
```

### Rotation

Rotation is a more involved operation. Taking a standard cartesian coordinate system:

![](MSVC2005/trig_cast.PNG)

+ Quadrant I - sine(x), cosine(x) and tangent(x) are all positive
+ Quadrant II - sine(x) > 0
+ Quadrant I - tangent(x) > 0
+ Quadrant I - cosine(x) > 0

Some conventions in 2D:

+ rotation occurs about an axis perpendicular to the 2D plane in a anticlockwise motion
+ C and C++ sine and cosine functions work with radians only

Later, we will outline how to map (transform) the standard viewport (with the origin at the top-left) with the four quadrants shown above.

It is also worth noting the following trigonometric identities with C and C++:

+ `csc(theta) = 1/sin(theta)`
+ `sec(theta) = 1/cos(theta)`
+ `cot(theta) = 1/tan(theta)`

Other useful identities include:

$$
sin^{2}{\theta} + cos^{2}{\theta} = 1
$$

For conversion: 

$$
sin{\theta} = cos{(\theta - \frac{\pi}{2})}
$$

For reflection:

$$
sin{\theta} = -sin{\theta}
$$

$$
cos{(-\theta)} = cos{\theta}
$$

For addition:

$$
sin{(\theta_{1} + \theta_{2})} = sin{\theta_{1}}cos{\theta_{2}} + cos{\theta_{1}}sin{\theta_{2}}
$$

$$
cos{(\theta_{1} + \theta_{2})} = cos{\theta_{1}}cos{\theta_{2}} - sin{\theta_{1}}sin{\theta_{2}}
$$

$$
sin{(\theta_{1} - \theta_{2})} = sin{\theta_{1}}cos{\theta_{2}} - cos{\theta_{1}}sin{\theta_{2}}
$$

$$
cos{(\theta_{1} - \theta_{2})} = cos{\theta_{1}}cos{\theta_{2}} + sin{\theta_{1}}sin{\theta_{2}}
$$

Referring to quadrant 1 for the moment, for a circle of radius `r`, one can characterise the polar coordinates of a point (or vertex) as:

$$
x = r cos{\theta} \\
y = r sin{\theta}
$$

Pictorially:

![](MSVC2005/r_sin_cos_theta.jpg)

If one were to rotate an additional $$\alpha$$ radians, then the resultant polar coordinates on the same axes would be:

$$
x_{rot} = r cos{(\theta + \alpha)} \\
y_{rot} = r sin{(\theta + \alpha)}
$$

It would be reasonable to see that on rotating anticlockwise, one can state $$x_{rot} < x$$ and $$y_{rot} > y$$. Taking the addition identity, rotating (x, y) by some angle $$\alpha$$, then along the abscissa:

$$
x_{rot} = r cos{(\theta + \alpha)} \\
x_{rot} = r (cos{\theta}cos{\alpha} - sin{\theta}sin{\alpha}) \\
x_{rot} = xcos{\alpha} - ysin{\alpha}
$$

Along the ordinate:

$$
y_{rot} = r sin{(\theta + \alpha)} \\
y_{rot} = r (sin{\theta}cos{\alpha} + cos{\theta}sin{\alpha}) \\
y_{rot} = ycos{\alpha} + xsin{\alpha}
$$

To conclude:

$$
x_{rot} = xcos{\alpha} - ysin{\alpha} \\ 
y_{rot} = xsin{\alpha} + ycos{\alpha}
$$

To reduce demand on the application, one can build a lookup table to convert between degrees and radians during initialisation:

```cpp
const double PI = 3.1415926535;

float cosLookup[360];
float sinLookup[360];

for (int ang = 0; ang < 360; ang++){
    // convert ang to radians
    float thetaRad = (float)ang*PI/(float)180;

    // insert next entry into table
    cosLookup[ang] = cos(thetaRad);
    sinLookup[ang] = sin(thetaRad);
}
```

Thus, looking up e.g. `cosLookup[5]` is equivalent to finding the $$cos{(5)}$$, for some angle 5 degrees.

Given that there would be a loss of accuracy when determining new coordinates (x, y) for small rotations, the above vertex list should be defined as a `float` (x, y) version, as:

```cpp
typedef struct VERTEX2DF_TYP {
	int x, y;
} VERTEX2DF, *VERTEX2DF_PTR;
```

Each vertex is stored in a array of type `VERTEX2DF_TYP` (F for `float`), in another structure:

```cpp
typedef struct POLYGON2DF_TYP {
	int state;
	int numVerts;
	int x0, y0;
	int xv, yv;
	DWORD colour;
	VERTEX2DF *vList;
} POLYGON2DF, *POLYGON2DF_PTR;
```

The draw and rotation functions would take the form:

```cpp
int draw2DFPolygon8Bit(POLYGON2DF_PTR polygon, UCHAR *videoBuffer, int lPitch){
	if (polygon->state){
		int index;
		for (index = 0; index < polygon->numVerts - 1; index++){
			drawClipLine8bit(
				// first endpoint
				polygon->vList[index].x + polygon->x0,
				polygon->vList[index].y + polygon->y0,
				// next endpoint
				polygon->vList[index + 1].x + polygon->x0,
				polygon->vList[index + 1].y + polygon->y0,
				polygon->colour,
				videoBuffer,
				lPitch);
		}

		// close the polygon
		drawClipLine8bit(
				// first endpoint
				polygon->vList[0].x + polygon->x0,
				polygon->vList[0].y + polygon->y0,
				// next endpoint
				polygon->vList[index].x + polygon->x0,
				polygon->vList[index].y + polygon->y0,
				polygon->colour,
				videoBuffer,
				lPitch);

		return(1);
	}

	return(0);
}

int rotatePolygon2D(POLYGON2DF_PTR poly, int thetaDeg){
	if (!poly)
		return(0);

	for (int currVert = 0; currVert < poly->numVerts; currVert++){
		
		float xr = 
			(float) poly->vList[currVert].x * cosLookup[thetaDeg] - 
				(float) poly->vList[currVert].y * sinLookup[thetaDeg];

		float yr = 
			(float)poly->vList[currVert].x * sinLookup[thetaDeg] + 
				(float)poly->vList[currVert].y * cosLookup[thetaDeg];

		poly->vList[currVert].x = xr;
		poly->vList[currVert].y = yr;
	}

	// return success
	return(1);
}
```

Generally, one should rotate the central point (about an axis) of a polygon and then refer to the local coordinates when rendering the new position of the polygon. Otherwise, with multiple rotations and loss of accuracy, it's possible to distort the original shape of the polygon.

### Scaling

Scaling involves recalculating the local coordinates according to some scaling factor, without changing the central coordinate.

The following scales polygons with `float` coordinates:

```cpp
int scalePolygon2DF(POLYGON2DF_PTR polygon, float sx, float sy){
	// validate
	if (!polygon || sx <= 0 || sy <= 0)
	   return(0);

	// loop and scale each point
	for (int curr_vert = 0; curr_vert < polygon->numVerts; curr_vert++){
		// scale and store result back
		polygon->vList[curr_vert].x *= sx;
		polygon->vList[curr_vert].y *= sy;
	}

	// return success
	return(1);
}
```

The following scales polygons with `int` coordinates:

```cpp
int scalePolygon2DI(POLYGON2DI_PTR polygon, float sx, float sy){
	// validate
	if (!polygon || sx <= 0 || sy <= 0)
	   return(0);

	// loop and scale each point
	for (int curr_vert = 0; curr_vert < polygon->numVerts; curr_vert++){
		// scale and store result back
		polygon->vList[curr_vert].x *= sx;
		polygon->vList[curr_vert].y *= sy;
	}

	// return success
	return(1);
}
```

### Review of matrices

In practice, transformations are carried out with matrices. Before proceeding, we review matrix properties and operations.

#### Properties

Matrices have dimensions `mxn`, where `m` is the number of rows and `n` is the number of columns. They express multiple linear equations.

An `identity matrix` __I__ is a square matrix in which all `elements` along the diagonal have the value 1. A `zero matrix` __0__ is a square matrix where all elements have the value zero.

#### Operations

The addition of matrices (or rather the sum of an element from one matrix and the corresponding element in another matrix) can only be performed between matrices of the same dimension.

Multiplication of a scalar quantity with a matrix involves all elements, for example:

3 __A__ = 
$$
3\begin{bmatrix}
a1 & b1 \\
a2 & b2
\end{bmatrix} = 
\begin{bmatrix}
3a1 & 3b1 \\
3a2 & 3b2
\end{bmatrix}
$$

Multiplication between two matrices  was demonstrated [previously](#finding-the-intersection-of-two-lines-in-matrix-form). The operation is non-commutative (with exception to identity matrices, zero matrices or two identical matrices) and always yields another matrix. It involves multiplying the elements of a row from the _first_ matrix with the elements of a column from the _second_ matrix. 

This also means that multiplication between matrices __A__ and __B__ if both matrices have the same _inner dimensions_: __A__ has dimensions `pxn` and __B__ has dimensions `nxq`, where `p`, `n` and `q` are integers. It is not necessary for `p` to equal `p` or for either matrix to be square.

Continuing, matrix multiplication involves calculating the sum of the products of each required element (i.e. the _dot product_), to eventually yield a matrix of dot products (scalars).

__Ax__ = 
$$
\begin{bmatrix}
a & b \\
c & d
\end{bmatrix} 
\begin{bmatrix}
x \\
y
\end{bmatrix} = 
\begin{bmatrix}
ax + by \\
cx + dy
\end{bmatrix} 
$$

The above product has the dimensions `2x1`, or following the above example, more generally: `pxq`.

#### Implementing matrix multiplication

To multiply two matrices, we can first define a structure for a `3x3` matrix (quite common to express three unknowns in 3D):

```cpp
typedef struct MATRIX3X3_TYP{
	float M[3][3];
} MATRIX3X3, *MATRIX3X3_PTR;
```

A `3x3` matrix can be initialised with:

```cpp
int matrixInit3X3(MATRIX3X3_PTR ma,
				  float m00, float m01, float m02,
				  float m10, float m11, float m12,
				  float m20, float m21, float m22){

	ma->M[0][0] = m00; ma->M[0][1] = m01; ma->M[0][2] = m02; 
	ma->M[1][0] = m10; ma->M[1][1] = m11; ma->M[1][2] = m12; 
	ma->M[2][0] = m20; ma->M[2][1] = m21; ma->M[2][2] = m22; 

	// return success
	return(1);
}
```

One can then define a function for the multiplication of two `3x3` matrices as:

```cpp
int multiplyMatrix(MATRIX3X3_PTR matrixA, MATRIX3X3_PTR matrixB, MATRIX3X3_PTR matrixProduct){
  for (int row = 0; row < 3; row++){
    for (int col = 0; col < 3; col++){
      // compute the dot product
	  float sum = 0;

	  for (int index = 0; index < 3; index++){
		if (matrixA->M[row][index] != 0 || matrixB->M[index][col] != 0){
		  sum += matrixA->M[row][index] * matrixB->M[index][col];
		}
	  }

	  matrixProduct->M[row][col] = sum;
    }
  }

  return(1);
}
```

### Transformations with matrices

In short, the coordinates are expressed as a matrix and then transformed by multiplying the matrix with another. Each operation (rotation, scaling and translation) are characterised by a specific transformation matrix.

In 2D, a point is expressed as a `row matrix` (or `row vector`) as `[x, y, 1]`, where the value 1 is used as a scaling factor. The scaling factor also renders the matrix with _homogeneous coordinates_, allowing the row matrix to be transformed by other `3xm` transformation matrices, and will be important when expressing 3D constructs (later).

One can slightly modify the aforementioned structure and multiplication function for a 1x3 matrix to handle transformations with matrices:

```cpp
typedef struct MATRIX1X3_TYP{
	float M[3];
} MATRIX1X3, *MATRIX1X3_PTR;
```

The multiplication of the `1x3` coordinate matrix with a `3x3` transformation matrix (again, note the order matters) would yield a product matrix with dimensions `1x3` with:

```cpp
int matrixMultiply1X3_3X3(MATRIX1X3_PTR ma, MATRIX3X3_PTR mb, MATRIX1X3_PTR mprod){
    for (int col = 0; col < 3; col++){
        // compute dot product from row of ma 
        // and column of mb

        float sum = 0;

        for (int row = 0; row < 3; row++){
			// add in next product pair
			sum += (ma->M[row] * mb->M[row][col]);
		}

        mprod->M[col] = sum;
	}
	
	return(1);
}
```

#### Translation

To translate a polygon, we need to adjust the central coordinates by some delta:

$$
xt = x + dx \\
yt = y + dy
$$

With the central coordinates __c__ expressed as a row matrix:

$$
\mathbf{c} =
\begin{bmatrix}
x & y & 1
\end{bmatrix} 
$$

then the transformation matrix __M__ required would be:

$$
\mathbf{M} =
\begin{bmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
dx & dy & 1
\end{bmatrix} 
$$

Then the product (the transformation) would be:

$$
\begin{align*}
	\mathbf{c'} &=
	\mathbf{cM} 
	\\
	&=
	\begin{bmatrix}
	x & y & 1
	\end{bmatrix}  
	\begin{bmatrix}
	1 & 0 & 0 \\
	0 & 1 & 0 \\
	dx & dy & 1
	\end{bmatrix} 
	\\
	&= 
	\begin{bmatrix}
	x + dx &
	y + dy &
	1
	\end{bmatrix}
\end{align*}
$$

The C++ function to translate a polygon (assumed float based) with matrices could be handled by:

```cpp
int translatePolygon2DFM(POLYGON2DF_PTR polygon, int dx, int dy){
	if (!polygon)
	   return(0);

	MATRIX3X3 mt; // used to hold translation transform matrix

	// initialize the translation matrix
	matrixInit3X3(&mt,1,0,0, 0,1,0, dx,dy,1); 

	// create a 1x3 matrix to do the transform
	MATRIX1X3 p0 = {polygon->x0, polygon->y0, 0};
	MATRIX1X3 pTemp = {0,0,0};

	// now translate via a matrix multiply
	matrixMultiply1X3_3X3(&p0, &mt, &pTemp);

	// now copy the result back into polygon
	polygon->x0 = pTemp.M[0];
	polygon->y0 = pTemp.M[1];

	// return success
	return(1);
}
```

The integer based polygon would essentially be the same.

#### Scaling

We scale each local coorindate so that we get:

$$
x_{s} = x(sx) \\
y_{s} = y(sy)
$$

The transformation matrix __M__ required would be:

$$
\mathbf{M} =
\begin{bmatrix}
sx & 0 & 0 \\
0 & sy & 0 \\
0 & 0 & 1
\end{bmatrix} 
$$

Then the product (the transformation) would be:

$$
\begin{align*}
	\mathbf{p'} &=
	\mathbf{pM} 
	\\
	&=
	\begin{bmatrix}
	x & y & 1
	\end{bmatrix}  
	\begin{bmatrix}
	sx & 0 & 0 \\
	0 & sy & 0 \\
	0 & 0 & 1
	\end{bmatrix}
	\\
	&= 
	\begin{bmatrix}
	x(sx) &
	y(sy) &
	1
	\end{bmatrix}
\end{align*}
$$

The C++ function to scale a polygon (assumed float based) with matrices could be handled by:

```cpp
int scalePolygon2DFM(POLYGON2DF_PTR polygon, float sx, float sy){
	if (!polygon || sx <=0 || sy <= 0)
	   return(0);

	MATRIX3X3 ms; // used to hold scaling transform matrix

	matrixInit3X3(&ms,sx,0,0, 
					  0,sy,0, 
					  0,0,1); 

	for (int curr_vert = 0; curr_vert < polygon->numVerts; curr_vert++){
		MATRIX1X3 p0 = {polygon->vList[curr_vert].x, polygon->vList[curr_vert].y, 0};
		MATRIX1X3 pTemp = {0,0,0};

		// now scale via a matrix multiply
		matrixMultiply1X3_3X3(&p0, &ms, &pTemp);

		// now copy the result back into vertex
		polygon->vList[curr_vert].x = pTemp.M[0];
		polygon->vList[curr_vert].y = pTemp.M[1];
	}

	// return success
	return(1);
}
```

#### Rotation

In this case, we need to adjust each local coordinate about a fixed central coordinate (no translation) as:

$$
x_{rot} = xcos{\alpha} - ysin{\alpha} \\ 
y_{rot} = xsin{\alpha} + ycos{\alpha}
$$

With the same local coordinate __p__, the transformation matrix __M__ required would, when multiplied, yield the required result:

$$
\begin{align*}
	\mathbf{p'} &= \mathbf{pM} 
	\\ &= 
	\begin{bmatrix}
	x & y & 1
	\end{bmatrix}  
	\begin{bmatrix}
	cos{\alpha} & sin{\alpha} & 0\\
	-sin{\alpha} & cos{\alpha} & 0 \\
	0 & 0 & 1
	\end{bmatrix}
	\\ 
	&= 
	\begin{bmatrix}
	xcos{\alpha} - ysin{\alpha} &
	xsin{\alpha} + ycos{\alpha} &
	1
	\end{bmatrix}
\end{align*}
$$

The C++ function to rotate a polygon (assumed float based) about the centre coordinate with matrices could be handled by:

```cpp
int rotatePolygon2DFM(POLYGON2DF_PTR polygon, int thetaDeg){
	if (!polygon)
	   return(0);

	// test for negative rotation angle
	if (thetaDeg < 0)
	   thetaDeg += 360;

	MATRIX3X3 mr; // used to hold rotation transform matrix

	matrixInit3X3(&mr, cosLookup[thetaDeg],sinLookup[thetaDeg],0,
					 -sinLookup[thetaDeg],cosLookup[thetaDeg],0, 
					  0,0,1); 

	for (int curr_vert = 0; curr_vert < polygon->numVerts; curr_vert++){
		MATRIX1X3 p0 = {polygon->vList[curr_vert].x, polygon->vList[curr_vert].y, 0};
		MATRIX1X3 pTemp;

		// now rotate via the rotation matrix mr
		matrixMultiply1X3_3X3(&p0, &mr, &pTemp);

		// now copy the result back into vertex
		polygon->vList[curr_vert].x = pTemp.M[0];
		polygon->vList[curr_vert].y = pTemp.M[1];
	}

	// return success
	return(1);
}
```

## Solid filled polygons

To render filled polygons, one must draw each edge and then raster (or scan) each row within the polygon, filling in the area.

This discussion will be limited to:

+ polygons (any number of sides) that are _convex_, i.e. no line segment exists in space that joins two points within the polygon that also crosses an area outside the polygon
+ polygons that do not have any edges that cross other edges (is a _simple polygon_)

### Triangles

There are four types of triangles to cover:

+ __flat top__: where the top two vertices have the same y-coordinate
+ __flat bottom__: where the bottom two vertices have the same y-coordinate
+ __right side major__: where all vertices have different y-coordinates, with the longest edge on the right-hand side
+ __left side major__: where all vertices have different y-coordinates, with the longest edge on the left-hand side

![](./MSVC2005/triangles.png)

As will be outlined shortly, quadrilaterals and other polygons with at least four sides can be broken down into triangles (a process referred to as _triangular deconstruction_).

In general, a simple way to drawing triangles is to break down triangles and all other polygons into flat top or flat bottom triangles. This is because filling in flat top or flat bottom triangles is simpler, and only involves drawing lines within the triangle from the top or bottom, without being concerned about slopes:

1. Compute the inverse of the gradient for each side of the flat top or flat bottom triangle, as _dx/dy_. The change in _x_ for each _y_ allows one to determine the width of the scanline.
2. Start at the vertex with its own y-coordinate (i.e. opposite flat top or flat bottom edge) and set some initial conditions x<sub>left</sub>, x<sub>right</sub> and y.
3. Add the inverted gradient _dx/dy_ of each side to x<sub>left</sub> and x<sub>right</sub> accordingly. This will set a trace between each edge.
4. Draw the line.
5. Repeat steps 3 and 4 until the full height of the triangle has been rasterised.

![](./MSVC2005/triangles_flat_bottom_filling.png)

The mathematical derivation is based on Cartesin coordinate systems. Going further, a gradient can be used to determine the new value of x for a change to one pixel in y.

$$ 
\begin{align*}
	m &= \frac{y_{k} - y_{k-1}}{x_{k} - x_{k-1}}
\end{align*}
$$

The coordinates $$(x_{k}, y_{k})$$ are on a scan line _above_ $$(x_{k-1}, y_{k-1})$$.

If we apply an iterative loop and scan downwards, we have:

$$
y_{k-1} - y_{k} = 1
$$

Then solving for the value of $$x_{k}$$ at a lower scan line:

$$
\begin{align*}
	\frac{1}{m} &= x_{k-1} - x_{k}
	\\
	x_{k-1} &= x_{k} + \frac{1}{m}
\end{align*}
$$

Computing the inverse of the gradient for both left and right-hand edges yields the scan line coordinates.

As an aside, for a flat top triangle for which scan lines go upwards, then

$$ 
\begin{align*}
	m &= \frac{y_{k+1} - y_{k}}{x_{k+1} - x_{k}}
\end{align*}
$$

With a change of scan line as:

$$
y_{k+1} - y_{k} = 1
$$

Then finally:


$$
\begin{align*}
	\frac{1}{m} &= x_{k+1} - x_{k}
	\\
	x_{k+1} &= x_{k} + \frac{1}{m}
\end{align*}
$$

Assuming we are working with __flat bottom__ triangles for now (i.e. triangular deconstruction is not required), then a suitable method would be:

```cpp
// inverted gradient for the left side
float dxy_left = (x2 - x0)/(y2 - y0);

// inverted gradient for the right side
float dxy_right = (x2 - x1)/(y2 - y1);

float x_left = x0;
float x_right = x1;

// note the upper vertex and lower edge are not drawn
for (int y = y0; y <= y2; y++){
  // assume colour is initialised/known
  drawLine((int) (x_left + 0.5), (int) (x_right + 0.5), y, colour);

  x_left += dxy_left;
  x_right += dxy_right;
}
```

### Triangular deconstruction

Breaking down a triangle into independent flat top or flat bottom triangles requires some thought. Overall, the approach is to determine the height of the short side of the triangle, and then trace a horizontal line across to the long edge. The triangle above would represent the flat bottom triangle and the triangle below would represent the flat top triangle.

![](./MSVC2005/triangle_deconstruction.png)

Some points to consider re. the algorithm:

+ Avoid _overdrawing_ the edges where both triangles intersect
+ Clip the image (that is the _image space_) _during_ triangle deconstruction
+ Avoid drawing single points (lone upper or lower vertices, and all horizontal straight edges)
+ Set up an ordering (convention) of the deconstructed triangles so that one can select/identify each (resultant) triangle from a list of triangles. We will follow the convention top to bottom, left to right.

The triangle deconstruction function is supported by flat top triangle and flat bottom triangle drawing functions. The polygon coordinates are provided in an anticlockwise manner.

To draw a flat top triangle (with vertex `(xb, yb)` opposite the flat top):

```cpp
void drawFlatTopTriangle(
	int xleft, int yleft, int xright, int yright, int xb, int yb,
	int colour, UCHAR *dest_buffer, int mempitch){

	float dx_right,    // the dx/dy ratio of the right edge of line
		  dx_left,     // the dx/dy ratio of the left edge of line
		  xStart, xEnd,    
		  height;

	int temp_x,        // used during sorting as temps
		temp_y,
		right,         // used by clipping
		left;

	// destination address of next scanline
	UCHAR *dest_addr = NULL;

	// test order of xleft and xright
	if (xright < xleft){
		temp_x = xright;
		xright = xleft;
		xleft = temp_x;
	}

	// compute delta's
	height = yb - yleft;

	dx_left  = (xb - xleft) / height;
	dx_right = (xb - xright) / height;

	// set starting points
	xStart = (float) xleft;
	xEnd = (float) xright + (float) 0.5;

	// perform y clipping
	if (yleft < minClipY){
	   xStart += dx_left*(float)(-yleft + minClipY);
	   xEnd += dx_right*(float)(-yleft + minClipY);

	   // reset yleft
	   yleft = minClipY;
	}

	if (yb > maxClipY)
	   yb = maxClipY;

	// compute starting address in video memory
	dest_addr = dest_buffer + yleft*mempitch;

	// test if x clipping is needed
	if (xleft >= minClipX && xleft <= maxClipX &&
		xright >= minClipX && xright <= maxClipX &&
		xb >= minClipX && xb <= maxClipX){
			
			for (temp_y = yleft; temp_y <= yb; temp_y++, dest_addr += mempitch){
				memset((UCHAR *)dest_addr + (unsigned int)xStart,
					colour, (unsigned int)(xEnd - xStart + 1));

				// adjust starting point and ending point
				xStart += dx_left;
				xEnd += dx_right;
			}

		} else {
			// clip x axis with slower version
			
			for (temp_y = yleft; temp_y <= yb; temp_y++, dest_addr += mempitch){
				// do x clip
				left  = (int)xStart;
				right = (int)xEnd;
				
				// adjust starting point and ending point
				xStart += dx_left;
				xEnd += dx_right;
				
				// clip line
				if (left < minClipX){
					left = minClipX;

					if (right < minClipX)
						continue;
				}

				if (right > maxClipX){
					right = maxClipX;
					
					if (left > maxClipX)
						continue;
				}
				
				memset((UCHAR *) dest_addr + (unsigned int)left,
					colour, (unsigned int)(right - left + 1));
			}
	}
}
```

To draw a flat bottom triangle (with vertex `(xt, yt)` opposite the flat bottom):

```cpp
void drawFlatBottomTriangle(
	int xt, int yt, int xleft, int yleft, int xright, int yright, 
	int colour, UCHAR *dest_buffer, int mempitch){

	float dx_right,    // the dx/dy ratio of the right edge of line
		dx_left,     // the dx/dy ratio of the left edge of line
		xStart, xEnd,
		height;

	int temp_x,        // used during sorting as temps
		temp_y,
		right,         // used by clipping
		left;

	// destination address of next scanline
	UCHAR *dest_addr;

	// test order of xleft and xright
	if (xright < xleft){
		temp_x = xleft;
		xleft     = xright;
		xright     = temp_x;
	}

	// compute delta's
	height = yright - yt;

	dx_left  = (xleft - xt) / height;
	dx_right = (xright - xt) / height;

	// set starting points
	xStart = (float) xt;
	xEnd = (float) xt; // +(float)0.5;

	// perform y clipping
	if (yt < minClipY){
		xStart += dx_left * (float)(-yt + minClipY);
		xEnd += dx_right * (float)(-yt + minClipY);

		// reset yt
		yt = minClipY;
	}

	if (yright > maxClipY)
		yright = maxClipY;

	// compute starting address in video memory
	dest_addr = dest_buffer + yt*mempitch;

	// test if x clipping is needed
	if (xt >= minClipX && xt <= maxClipX &&
		xleft >= minClipX && xleft <= maxClipX &&
		xright >= minClipX && xright <= maxClipX){
			
			for (temp_y = yt; temp_y <= yright; temp_y++, dest_addr += mempitch){
				memset((UCHAR  *)dest_addr + (unsigned int)xStart,
					colour,(unsigned int)(xEnd - xStart + 1));

				// adjust starting point and ending point
				xStart += dx_left;
				xEnd += dx_right;
			}

	} else {
		// clip x axis with slower version

		for (temp_y = yt; temp_y <= yright; temp_y++, dest_addr += mempitch){
			// do x clip
			left  = (int)xStart;
			right = (int)xEnd;

			// adjust starting point and ending point
			xStart += dx_left;
			xEnd += dx_right;

			// clip line
			if (left < minClipX){
				left = minClipX;

				if (right < minClipX)
					continue;
			}

			if (right > maxClipX){
				right = maxClipX;

				if (left > maxClipX)
					continue;
			}
			
			memset((UCHAR *)dest_addr + (unsigned int)left,
				colour,(unsigned int)(right - left + 1));
		}
	}
}
```

Finally, to draw a triangle, with potential to deconstruct and build triangles with above helper methods:

![](./MSVC2005/triangle_deconstruction_coords.png)

```cpp
void drawTriangle2DI(
	int x1, int y1, int x2, int y2, int x3, int y3,
	int colour, UCHAR *dest_buffer, int mempitch){

	int temp_x, // used for sorting
		temp_y,
		new_x;

	// test for h lines and v lines
	if ((x1 == x2 && x2 == x3)  ||  (y1 == y2 && y2 == y3))
		return;

	// sort p1, p2, p3 in ascending y order
	if (y2 < y1){
		temp_x = x2;
		temp_y = y2;
		x2     = x1;
		y2     = y1;
		x1     = temp_x;
		y1     = temp_y;
	}

	// now we know that p1 and p2 are in order
	if (y3 < y1){
		temp_x = x3;
		temp_y = y3;
		x3     = x1;
		y3     = y1;
		x1     = temp_x;
		y1     = temp_y;
	}

	// finally test y3 against y2
	if (y3 < y2){
		temp_x = x3;
		temp_y = y3;
		x3     = x2;
		y3     = y2;
		x2     = temp_x;
		y2     = temp_y;

	}

	// do trivial rejection tests for clipping
	if ( y3 < minClipY || y1 > maxClipY ||
		(x1 < minClipX && x2 < minClipX && x3 < minClipX) ||
		(x1 > maxClipX && x2 > maxClipX && x3 > maxClipX) )
		return;

	if (y1 == y2){

		// this means (x3, y3) are the lower vertex;
		// coords: (xleft, yleft), (xright, yright), (xb, yb)
		drawFlatTopTriangle(x1, y1, x2, y2, x3, y3, colour, dest_buffer, mempitch);

	} else if (y2 == y3){

		// this means (x1, y1) are the top vertex;
		// coords: (xt, yt), (xleft, yleft), (xright, yright)
		drawFlatBottomTriangle(x1, y1, x2, y2, x3, y3, colour, dest_buffer, mempitch);

	} else {
		// general triangle that's needs to be broken up along long edge
		new_x = x1 + (int)(0.5+(float)(y2 - y1) * (float)(x3 - x1)/(float)(y3 - y1));

		// coords: (xt, yt), (xleft, yleft), (xright, yright)
		drawFlatBottomTriangle(x1, y1, new_x, y2, x2, y2, colour, dest_buffer, mempitch);

		// coords: (xleft, yleft), (xright, yright), (xb, yb)
		drawFlatTopTriangle(x2, y2, new_x, y2, x3, y3, colour, dest_buffer, mempitch);
	}
}
```

Note, the application of [_fixed-point arithmetic_](https://en.wikipedia.org/wiki/Fixed-point_arithmetic#Comparison_with_floating-point) while more appropriate for much older game engines and CPUs, these days CPUs and GPUs have better support for floating-point arithmetic (as applied above).

#### Triangulating quadrilaterals

Assuming the quadrilateral coordinates are set out in a clockwise manner, one can deconstruct it as two triangles by taking one triangle as vertices 0, 1 and 3, and a second triangle as vertices 1, 2 and 3.

```cpp
void drawQuad2DI(int x0, int y0, int x1, int y1, int x2, int y2, int x3, int y3, 
				 int colour, UCHAR* destBuffer, int memPitch){

	// this assumes x0 to x3 are given in a clockwise manner
	drawTriangle2DI(x0, y0, x1, y1, x3, y3, colour, destBuffer, memPitch);
	drawTriangle2DI(x1, y1, x2, y2, x3, y3, colour, destBuffer, memPitch);
}
```

#### Triangulating polygons

The following discussion is limited to convex polygons. Concave polygons are generally more complex to triangulate.

One recursive approach involves the following algorithm:

1. Take the first three nearest neighbour vertices and create a triangle. Render the triangle.
2. If there are at least three vertices remaining, then repeat step 1. Otherwise stop.

![](./MSVC2005/polygon_triangulation.png)

### Rasterising polygons without triangulation - scan line filling

Another alternative involves

+ Establish the order of the vertices top to bottom, left to right.
+ Start at the (for example) topmost vertex
+ Calculate the inverse of the gradient for both left and right-hand edges (the _rasterisation interpolants_)
+ Rasterise a scan line
  - If located at another vertex, recompute the appropriate interpolant
  - If the next vertex is not found, increment to the next scan line
+ Repeat until the entire polygon has been rasterised

In regards to clipping, the above alogorithm would need to determine if a point on the polygon needs to be clipped. 

In this case, we are clipping in _image space_, which is a characterisation of an entity (a point, a line, a polygons etc.) in consideration to the viewport and its resolution. Image space characterisation is really an approximation of the entity because a finite grid of pixels can never truly accommodate an infinite (continuous) coordinate system. Clipping in image space involves filtering on a pixel basis within the viewport.

Large objects are always best described in _object space_ which contain everything needed to characterise an entity because they are based on vectors, and not based on the viewports they could be drawn with. Large objects in image space are almomst certainly approximations because they are dependent on the viewport resolution. Sometimes, the pixel level description is somewhat skewed from the vector based description.

Entities always start from object space and are then mapped to image space. One can clip by either:

+ Clipping the object while in object space, before drawing the clipped object on the viewport. This completely changes the description of the entity and may involve loss of information (or require recalculation of geometry for the next frame). However, mapping to the viewport will be quick because by now there is nothing outside the viewport that would need to be mapped.
+ Clipping in image space. The whole entity is first mapped to the viewport in image space before being clipped while in image space. The original object space description is not altered. The downside here is that all entities must be mapped to the viewport (some may never be shown on the viewport) and would be slower.

![](./MSVC2005/polygon_no_triangulation.png)

In the present algorithm, we clip in image space. This may introduce more edges.

If we were to apply a triangulation algorithm then the introduction of more edges would result in more triangulation to perform. However, in this case we are rasterising a polygon on a scan line basis, not via triangulation.

![](./MSVC2005/scan_line_raster.png)

Clipping a convex polygon with a convex clipping rectangle will always yield another convex polygon.

```cpp
void scanLineFilledPolygon2DI(POLYGON2DI_PTR polygon, UCHAR *vbuffer, int mempitch){

	// this method rasterises the polygon per scan line while updating the 
	// interpolants whenever a new vertex is reached

	int ydiff1, ydiff2,         // difference between starting x and ending x
		xdiff1, xdiff2,         // difference between starting y and ending y
		start,                  // starting offset of line between edges
		length,                 // distance from edge 1 to edge 2
		errorterm1, errorterm2, // error terms for edges 1 & 2
		offset1, offset2,       // offset of current pixel in edges 1 & 2
		count1, count2,         // increment count for edges 1 & 2
		xunit1, xunit2;         // unit to advance x offset for edges 1 & 2

	// initialize count of number of edges involved
	int edgecount = polygon->numVerts - 1;

	// A. determine which vertex is at top of polygon-----------------------

	int firstVertIndex = 0;         // start by assuming vertex 0 is at top

	int min_y = polygon->vList[0].y; // find y coordinate of vertex 0

	for (int index = 1; index < polygon->numVerts; index++){  
		if ((polygon->vList[index].y) < min_y) {  
			// is another vertex higher?
			firstVertIndex = index;                   
			min_y = polygon->vList[index].y;
		}
	}

	// B. finding starting and ending vertices of first two edges-----------

	// get starting vertex of edge 1
	int startvert1Index = firstVertIndex;

	// get starting vertex of edge 2
	int startvert2Index = firstVertIndex;

	int xstart1 = polygon->vList[startvert1Index].x + polygon->x0;
	int ystart1 = polygon->vList[startvert1Index].y + polygon->y0;
	int xstart2 = polygon->vList[startvert2Index].x + polygon->x0;
	int ystart2 = polygon->vList[startvert2Index].y + polygon->y0;

	// get ending vertex of edge 1
	int endvert1Index = startvert1Index - 1;

	if (endvert1Index < 0)
		endvert1Index = polygon->numVerts - 1;

	// get x & y coordinates of ending vertices
	int xend1 = polygon->vList[endvert1Index].x + polygon->x0;      
	int yend1 = polygon->vList[endvert1Index].y + polygon->y0; 

	// get ending vertex of edge 2
	int endvert2Index = startvert2Index + 1;           

	if (endvert2Index == (polygon->numVerts)) 
		endvert2Index = 0;

	// get x & y coordinates of ending vertices
	int xend2 = polygon->vList[endvert2Index].x + polygon->x0;      
	int yend2 = polygon->vList[endvert2Index].y + polygon->y0;

	// C. draw the polygon-------------------------------------

	while (edgecount > 0){    
		// continue drawing until all edges drawn
		offset1 = mempitch * ystart1 + xstart1;
		offset2 = mempitch * ystart2 + xstart2;

		// initialize error terms
		// for edges 1 & 2
		errorterm1 = 0;        
		errorterm2 = 0;           

		// get absolute value of
		if ((ydiff1 = yend1 - ystart1) < 0) 
			ydiff1 =- ydiff1;

		// x & y lengths of edges
		if ((ydiff2 = yend2 - ystart2) < 0) 
			ydiff2 =- ydiff2;

		if ((xdiff1 = xend1 - xstart1) < 0){               
			// get value of length
			// calculate X increment
			xunit1 =- 1;                    
			xdiff1 =- xdiff1;
		} else {
			xunit1 = 1;
		}

		if ((xdiff2 = xend2 - xstart2) < 0){
			// Get value of length
			// calculate X increment
			xunit2 =- 1;                   
			xdiff2 =- xdiff2;
		} else {
			xunit2 = 1;
		}

		// choose which of four routines to use
		if (xdiff1 > ydiff1){    
			// if x length of edge 1 is greater than y length
			if (xdiff2 > ydiff2){  
				// if X length of edge 2 is greater than y length

				// increment edge 1 on X and edge 2 on X:
				count1 = xdiff1;    // edge 1
				count2 = xdiff2;    // edge 2

				while (count1 && count2){  
					// continue drawing until one edge is done
					// calculate edge 1:
					while ((errorterm1 < xdiff1) && (count1 > 0)){ 
						// finished w/edge 1?

						if (count1--){     
							// count down on edge 1
							offset1 += xunit1;  // increment pixel offset
							xstart1 += xunit1;
						}

						errorterm1 += ydiff1; // increment error term

						if (errorterm1 < xdiff1) {  
							// if not more than XDIFF

							// ...plot a pixel
							vbuffer[offset1] = (UCHAR)polygon->colour; 
						}
					}

					// if time to increment X, restore error term
					errorterm1 -= xdiff1; 

					// calculate edge 2:

					while ((errorterm2 < xdiff2) && (count2 > 0)){
						// finished w/edge 2?
						if (count2--){
							// count down on edge 2

							// increment pixel offset
							offset2 += xunit2;  
							xstart2 += xunit2;
						}

						// increment error term
						errorterm2 += ydiff2;

						if (errorterm2 < xdiff2){  
							// if not more than XDIFF

							// ...plot a pixel
							vbuffer[offset2] = (UCHAR)polygon->colour;  
						}
					}

					// if time to increment X, restore error term
					errorterm2 -= xdiff2;

					// draw line from edge 1 to edge 2:

					// determine length of horizontal line
					length = offset2 - offset1;

					if (length < 0){
						// make it positive
						// and set START to edge 2
						length =- length;       
						start = offset2;        
					} else {
						// else set START to edge 1
						start = offset1;
					}

					for (int index = start; index < start + length + 1; index++){  
						// From edge to edge..draw the line
						vbuffer[index] = (UCHAR)polygon->colour;         
					}

					// advance edge 1 offset to next line
					offset1 += mempitch;           
					ystart1++;

					// advance edge 2 offset to next line
					offset2 += mempitch;           
					ystart2++;
				}
			} else {
				// increment edge 1 on X and edge 2 on Y:
				count1 = xdiff1;    // edge 1
				count2 = ydiff2;    // edge 2

				while (count1 && count2){  
					// continue drawing until one edge is done

					// calculate edge 1:
					while ((errorterm1 < xdiff1) && (count1 > 0)){ 
						// finished w/edge 1?

						if (count1--){
							// count down on edge 1
							// increment pixel offset
							offset1 += xunit1;  
							xstart1 += xunit1;
						}

						// increment error term
						errorterm1 += ydiff1;

						if (errorterm1 < xdiff1){ 
							// If not more than XDIFF
							// ...plot a pixel
							vbuffer[offset1] = (UCHAR)polygon->colour; 
						}
					}

					// If time to increment X, restore error term
					errorterm1 -= xdiff1;

					// calculate edge 2:
					// increment error term
					errorterm2 += xdiff2;

					if (errorterm2 >= ydiff2){ 
						// if time to increment Y...

						// ...restore error term
						errorterm2 -= ydiff2;       

						// ...and advance offset to next pixel
						offset2 += xunit2;           
						xstart2 += xunit2;
					}

					count2--;

					// draw line from edge 1 to edge 2:
					// determine length of horizontal line
					length = offset2 - offset1;

					if (length < 0){ 
						// ...make it positive
						// and set START to edge 2
						length =- length;       
						start = offset2;        
					} else {
						// else set START to edge 1
						start = offset1; 
					}

					// from edge to edge
					for (int index = start; index < start + length + 1; index++){
						// ...draw the line
						vbuffer[index] = (UCHAR)polygon->colour;
					}

					// advance edge 1 offset to next line
					offset1 += mempitch;           
					ystart1++;
					// advance edge 2 offset to next line
					offset2 += mempitch;           
					ystart2++;
				}
			}
		} else {
			if (xdiff2 > ydiff2){
				// increment edge 1 on Y and edge 2 on X:

				count1 = ydiff1;  // count for Y increment on edge 1
				count2 = xdiff2;  // count for X increment on edge 2

				while(count1 && count2){  
					// continue drawing until one edge is done
					// calculate edge 1:

					errorterm1 += xdiff1; // Increment error term

					// if time to increment Y...
					if (errorterm1 >= ydiff1){  
						// ...restore error term
						errorterm1 -= ydiff1; 

						// ...and advance offset to next pixel
						offset1 += xunit1;            
						xstart1 += xunit1;
					}

					count1--;

					// Calculate edge 2:

					while ((errorterm2 < xdiff2) && (count2 > 0)){ 
						// finished w/edge 1?

						if (count2--){ 
							// count down on edge 2
							// increment pixel offset
							offset2 += xunit2;  
							xstart2 += xunit2;
						}

						// increment error term
						errorterm2 += ydiff2;

						if (errorterm2 < xdiff2){  
							// if not more than XDIFF
							// ...plot a pixel
							vbuffer[offset2] = (UCHAR)polygon->colour; 
						}
					}

					// if time to increment X, restore error term
					errorterm2 -= xdiff2;  

					// draw line from edge 1 to edge 2:

					// determine length of horizontal line
					length = offset2 - offset1;

					if (length < 0){
						// ...make it positive
						// and set START to edge 2
						length =- length;  
						start = offset2;   
					} else {
						// else set START to edge 1
						start = offset1;  
					}

					// from edge to edge...
					for (int index = start; index < start + length + 1; index++){
						// ...draw the line
						vbuffer[index] = (UCHAR)polygon->colour;      
					}

					// advance edge 1 offset to next line
					offset1 += mempitch;         
					ystart1++;

					// advance edge 2 offset to next line
					offset2 += mempitch;         
					ystart2++;
				}
			} else {
				// increment edge 1 on Y and edge 2 on Y:
				count1 = ydiff1;  // edge 1
				count2 = ydiff2;  // edge 2

				while(count1 && count2){
					// continue drawing until one edge is done
					// calculate edge 1:

					// increment error term
					errorterm1 += xdiff1;

					if (errorterm1 >= ydiff1){                           
						// if time to increment Y

						// ...restore error term
						// ...and advance offset to next pixel
						errorterm1 -= ydiff1;         
						offset1 += xunit1;            
						xstart1 += xunit1;
					}

					count1--;

					// calculate edge 2:

					// increment error term
					errorterm2 += xdiff2;

					// if time to increment Y
					if (errorterm2 >= ydiff2){
						// ...restore error term
						errorterm2 -= ydiff2;     
						// ...and advance offset to next pixel
						offset2 += xunit2;            
						xstart2 += xunit2;
					}

					--count2;

					// draw line from edge 1 to edge 2:

					// determine length of horizontal line
					length = offset2 - offset1;

					if (length < 0){
						// ...make it positive
						// and set START to edge 2
						length =- length;        
						start = offset2;         
					} else {
						// else set START to edge 1
						start = offset1;   
					}

					// from edge to edge
					for (int index = start; index < start + length + 1; index++){
						// ...draw the line
						vbuffer[index] = (UCHAR)polygon->colour;   
					}

					// advance edge 1 offset to next line
					offset1 += mempitch;            
					ystart1++;

					// advance edge 2 offset to next line
					offset2 += mempitch;            
					ystart2++;
				}
			}
		} 

		// another edge (at least) is complete. Start next edge, if any.
		if (!count1){                      
			// if edge 1 is complete...

			// decrement the edge count (leave while loop if 0)
			--edgecount;           

			// make ending vertex into start vertex
			// and get new ending vertex
			startvert1Index = endvert1Index;   
			--endvert1Index;

			if (endvert1Index < 0)
				endvert1Index = polygon->numVerts - 1;

			// get x & y of new end vertex
			xend1 = polygon->vList[endvert1Index].x + polygon->x0;  
			yend1 = polygon->vList[endvert1Index].y + polygon->y0;
		}

		if (!count2){                     
			// if edge 2 is complete...

			// decrement the edge count (leave while loop if 0)
			--edgecount;

			// make ending vertex into start vertex
			startvert2Index = endvert2Index;  

			// and get new ending vertex
			endvert2Index++;

			if (endvert2Index == (polygon->numVerts)) 
				endvert2Index = 0;

			// get x & y of new end vertex
			xend2 = polygon->vList[endvert2Index].x + polygon->x0;  
			yend2 = polygon->vList[endvert2Index].y + polygon->y0;
		}
	}
}
```

## Collision Detection

There are two methods shown here that can process collision detection between polygons: _bounding circle_ (or _bounding sphere_ in 3D), and _bounding box_.

### Bounding circle (sphere)

This involves setting out a circle about the centre of the polygon (x0, y0), with a radius that fully or partly encompasses then entire polygon. The bounding circle radius can be determined outside of the main game loop.

With the bounding circle or sphere readied, the distance between two points (to determine the distance between the centre and some vertex of the polygon) can be determined using Pythagoras' theorem. However, this calculation uses square roots in 2D (and cubic roots in 3D) and is therefore slow.

One way of getting around this is to apply an approximation, based on the Taylor and Maclaurin series. 

```cpp
#define MIN(a, b) ((a < b) ? a : b)
#define MAX(a, b) ((a > b) ? a : b)

#define SWAP(a, b, t) {t=a; a=b; b=t;}

// approximate the distance for delta e.g. ((x1 - x2), (y1 - y2))
int fastDistance2D(int deltax, int deltay){
	// only interested in scalar quantities here
	deltax = abs(deltax);
	deltay = abs(deltay);

	int min = MIN(deltax, deltay);

	return(deltax + deltay - (min >> 1) - (min >> 2) + (min >> 4));
}

// approximate the distance for deltas
int fastDistance3D(float fx, float fy, float fz){
	int temp;
	int x, y, z;

	x = fabs(fx) * 1024;
	y = fabs(fy) * 1024;
	z = fabs(fz) * 1024;

	if (y < x) SWAP(x, y, temp);
	if (z < y) SWAP(y, z, temp);
	if (y < x) SWAP(x, y, temp);

	int dist = (z + 11*(y >> 5) + (x >> 2));

	return (float)(dist >> 10);
}
```

In the context of collision detection, we are only interested in identifying a zero (or by approximation, zero) distance between two points. The actual distance is of no interest for this part. It's therefore feasible to optimise the calculation (of the distance) by comparing the square of the difference, as opposed to the square root.

Given a point on a different, incoming polygon, one can determine the distance (with the above approximation) in realtime, between the point and the centre of the circle and determine if the distance to the radius. If the distance is less than or equal to the radius, then there is a collision. 

### Bounding box

A bounding circle would only be suitable for polygons which resemble circles. In other cases, a bounding box (as a square or rectangle) may be more appropriate.

The dimensions of a bounding box involve four edges (or four corners), unlike a bounding circle which involves a radius. The box is established by picking coordinates with the origin at the top-left (so e.g. top left vertex would be (x_min, y_min), a top right vertex would be (x_max, y_min)) such that all polygon vertices lie within the box.

```cpp
int getBoundingBoxPoly2DI(POLYGON2DI_PTR poly, float &xMin, float &xMax, float &yMin, float &yMax){
	if (poly->numVerts == 0){
		return(0);
	}

	// assume here that the poly vertices are relative to (0, 0)
	xMax = yMax = xMin = yMin = 0;

	// iterate through each vertex of the polygon to determine the bounding box
	for (int index = 0; index < poly->numVerts; index++){
		if (poly->vList[index].x > xMax){
			xMax = poly->vList[index].x;
		}

		if (poly->vList[index].x < xMin){
			xMin = poly->vList[index].x;
		}

		if (poly->vList[index].y > yMax){
			yMax = poly->vList[index].y;
		}

		if (poly->vList[index].y < xMin){
			xMin = poly->vList[index].y;
		}		
	}
}
```

To determine if two polygons have collided at runtime, one can determine if a corner of the bounding box A of one polygon resides inside in the bounding box B of the other polygon (one may need to swap boxes A and B).

```cpp
// for a bounding box defined by top-left (x1, y1) and bottom right (x2, y2)
// test for a corner of a different box (xC, yC)
int pointIsContained(int xC, int yC, int x1, int y1, int x2, int y2){
	if (xC >= x1 && xC <= x2){
		if (yC >= y1 && yC <= y2){
			// point (xC, yC) is contained
			return(1);
		}
	}

	return(0);
}
```

## Timing and synchronisation with Windows

Locking the framerate can be achieved by forcing the next frame to render according the Windows clock. The time elapsed since Windows started (measured in milliseconds) can be determined with the Win32 function `GetTickCount()`. The main loop then waits until the required time has elapsed:

```cpp
// retains the time in milliseconds since Windows
// was started (the current clock tick count)
DWORD timePostWindowsStartedMs = 0;

// starting an iteration...

int gameMain(void *params = NULL, int numParams = 0){
	// in the main loop
	// initialise the current time elapsed
	GetClock();

	// do stuff

	// done, determine when the next frame can start

	// sync frame rate to 30 fps (wait 33 milliseconds)
	WaitClock(33);
}

// ...start the next iteration
```

The helper functions required are set out below:

```cpp
// get the time in milliseconds since Windows was started
DWORD GetClock(void){
	return(GetTickCount());
}

// save the current tick count
DWORD StartClock(void){
	return(timePostWindowsStartedMs = GetClock());
}

// returns the current tick count after the specified count has elapsed
DWORD WaitClock(DWORD count){
	while((GetClock() - timePostWindowsStartedMs) < count);

	return(GetClock());
}
```

This is more consistent method than simply using `Sleep(33)`, which ignores the actual time elapsed when an iteration started.
