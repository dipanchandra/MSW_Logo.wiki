
## Try the following codes and write them in your notebook :



## 1. Write a Logo repeat primitive

In MSW Logo, you can use the `REPEAT` primitive to repeat a set of commands multiple times, which is perfect for creating patterns. To create a pattern using circles, you'll need to use the `CIRCLE` command to draw a circle, and then use `REPEAT` to repeat the drawing of circles in a circular pattern.

Here's how you can write a MSW Logo program that uses the `REPEAT` primitive to make a pattern using circles:

```logo
TO pattern
  REPEAT 36 [  ; Repeat the following 36 times (360 degrees / 10 degrees)
    CIRCLE 50  ; Draw a circle with radius 50
    RT 10      ; Turn right by 10 degrees to create a circular pattern
  ]
END
```

### Explanation:
- `REPEAT 36`: This repeats the block of commands inside the square brackets 36 times. Since 360 degrees (a full circle) divided by 10 degrees (the turn angle) equals 36, this will make the circles form a circular pattern.
- `CIRCLE 50`: Draws a circle with a radius of 50.
- `RT 10`: After drawing each circle, it rotates the turtle by 10 degrees to the right, so that each subsequent circle is placed slightly rotated from the previous one.

To run the pattern, type `pattern` in the command line of MSW Logo, and you will see a pattern of 36 circles arranged in a circular design.



**Explanation**:


REPEAT 36: This repeats the block of commands inside the square brackets 36 times. Since 360 degrees (a full circle) divided by 10 degrees (the turn angle) equals 36, this will make the circles form a circular pattern.

CIRCLE 50: Draws a circle with a radius of 50.

RT 10: After drawing each circle, it rotates the turtle by 10 degrees to the right, so that each subsequent circle is placed slightly rotated from the previous one.

To run the pattern, type pattern in the command line of MSW Logo, and you will see a pattern of 36 circles arranged in a circular design.


***


**b.) To make patterns with rectangle**

To create patterns with rectangles in MSW Logo, we can use the `REPEAT` primitive to create a series of rectangles arranged in different ways. Below are a few different patterns you can make with rectangles:

### 1. **Grid Pattern (Multiple Rectangles in a Grid)**
In this example, we'll create a grid pattern by drawing multiple rectangles in rows and columns.

```logo
TO rectangle
  REPEAT 2 [FD 100 RT 90 FD 50 RT 90]  ; Draw a rectangle (width 100, height 50)
END

TO gridPattern
  REPEAT 5 [  ; Repeat 5 times for rows
    REPEAT 5 [  ; Repeat 5 times for columns
      rectangle  ; Draw a rectangle
      FD 110     ; Move forward 110 units (width + small gap)
    ]
    BK 550       ; Go back to the beginning of the row (5 rectangles x 110 units)
    RT 90        ; Turn right 90 degrees to go to the next row
    FD 60        ; Move forward 60 units (height of the rectangle + small gap)
    LT 90        ; Turn left 90 degrees to face the original direction
  ]
END
```

### Explanation:
- The `rectangle` procedure draws a rectangle with width 100 and height 50.
- The `gridPattern` procedure uses two nested `REPEAT` loops:
  - The outer loop repeats 5 times to create 5 rows of rectangles.
  - The inner loop repeats 5 times to create 5 columns of rectangles.
- After each rectangle is drawn, we move forward by 110 units (`FD 110`), which is the width of the rectangle plus a small gap.
- After finishing a row, we move the turtle back to the starting point of the row and move down a little (`FD 60`) to start the next row.

### 2. **Circular Pattern (Rectangles Arranged in a Circle)**
Now, let's create a circular pattern where rectangles are arranged in a circular fashion.

```logo
TO rectangle
  REPEAT 2 [FD 100 RT 90 FD 50 RT 90]  ; Draw a rectangle (width 100, height 50)
END

TO circlePattern
  REPEAT 36 [  ; Repeat 36 times (to make a full circle)
    rectangle   ; Draw a rectangle
    RT 10       ; Rotate by 10 degrees after each rectangle
  ]
END
```

### Explanation:
- The `rectangle` procedure is the same as before.
- The `circlePattern` procedure uses the `REPEAT 36` to draw 36 rectangles, each rotated by 10 degrees (`RT 10`) after being drawn, which arranges the rectangles in a circular pattern.

### 3. **Spiral Pattern (Rectangles in a Spiral)**
This example will create a spiral pattern by gradually increasing the size of the rectangles and rotating them after each one.

```logo
TO rectangle :width :height
  REPEAT 2 [FD :width RT 90 FD :height RT 90]  ; Draw a rectangle with given width and height
END

TO spiralPattern
  REPEAT 36 [  ; Repeat 36 times to create a spiral
    rectangle 100 50  ; Draw a rectangle with width 100 and height 50
    RT 10             ; Turn 10 degrees to rotate the rectangle
    FD 10             ; Move forward slightly to spread the rectangles apart
    MAKE "width :width + 10  ; Increase width for the next rectangle
    MAKE "height :height + 5  ; Increase height for the next rectangle
  ]
END
```

### Explanation:
- The `rectangle` procedure takes two inputs: `:width` and `:height`, which allows you to customize the size of the rectangles.
- The `spiralPattern` procedure uses `REPEAT 36` to draw a total of 36 rectangles, each slightly larger than the last one.
- After each rectangle, we rotate the turtle 10 degrees (`RT 10`), move the turtle forward (`FD 10`) to spread out the rectangles, and then gradually increase the width and height of the next rectangle.

### 4. **Rotating Pattern (Rectangles Rotating Around a Point)**
In this example, rectangles will rotate around a fixed point.

```logo
TO rectangle
  REPEAT 2 [FD 100 RT 90 FD 50 RT 90]  ; Draw a rectangle (width 100, height 50)
END

TO rotatePattern
  REPEAT 36 [  ; Repeat 36 times (to make a full rotation)
    rectangle   ; Draw a rectangle
    RT 10       ; Turn right by 10 degrees to rotate the rectangle
    FD 100      ; Move forward by 100 units to move to the next position
    BK 100      ; Move backward to the original position (so the rotation happens around a fixed point)
  ]
END
```

### Explanation:
- The `rectangle` procedure remains the same.
- In the `rotatePattern` procedure, after each rectangle is drawn, the turtle moves forward (`FD 100`), draws the rectangle, then moves backward (`BK 100`) to return to the center, and rotates by 10 degrees to create a rotation effect.
- The rectangles are drawn at different positions in a rotating pattern around a fixed point.

---

***
## c.) To make patterns with Hexagon

3.) To create patterns with hexagons in MSW Logo, you can use the `REPEAT` primitive to draw a hexagon and then repeat it in a specific arrangement, such as in a circular or grid pattern.

### 1. **Single Hexagon**
Let's start by creating a procedure to draw a single hexagon. Since a hexagon has six sides, we can use `REPEAT 6` to repeat the movement six times.

### Code for Drawing a Single Hexagon:

```logo
TO hexagon
  REPEAT 6 [FD 100 RT 60]  ; Repeat 6 times: move forward 100 units and turn right by 60 degrees
END
```

- `FD 100`: Move forward by 100 units.
- `RT 60`: Turn right by 60 degrees after each side. This ensures that each interior angle of the hexagon is 120 degrees (since the turtle is turning by 60 degrees at each corner).

### 2. **Hexagonal Grid Pattern**
Now, we can use the `REPEAT` primitive to draw multiple hexagons in a grid pattern. To do this, we need to move the turtle in both the x and y directions, ensuring the hexagons are aligned in a regular grid.

### Code for Hexagonal Grid Pattern:

```logo
TO hexagon
  REPEAT 6 [FD 100 RT 60]  ; Draw a hexagon with 6 sides of length 100
END

TO hexagonalGrid
  REPEAT 5 [  ; Repeat 5 times for the rows
    REPEAT 5 [  ; Repeat 5 times for the columns
      hexagon     ; Draw a hexagon
      FD 200      ; Move forward by 200 units to the next hexagon (horizontal distance between centers)
    ]
    BK 1000       ; Move back to the beginning of the row (5 hexagons x 200 units)
    RT 90         ; Turn right 90 degrees to prepare for the next row
    FD 173        ; Move forward by 173 units (vertical distance between rows)
    LT 90         ; Turn left 90 degrees to face the original direction
  ]
END
```

### Explanation:
- **`hexagon` Procedure**: Draws a single hexagon.
- **`hexagonalGrid` Procedure**: Uses two nested `REPEAT` loops to create a grid of hexagons.
  - The outer `REPEAT 5` loop creates 5 rows of hexagons.
  - The inner `REPEAT 5` loop creates 5 hexagons in each row.
  - After each hexagon, the turtle moves forward by `200 units` (this is the horizontal distance between the centers of adjacent hexagons).
  - After finishing a row, the turtle moves back (`BK 1000`) to the starting position of the row, then moves forward by `173 units` (vertical distance between rows). The vertical spacing comes from the geometry of the hexagon.

### 3. **Hexagonal Pattern in a Circle**
Now, let's create a pattern where hexagons are arranged in a circular pattern.

### Code for Hexagonal Pattern in a Circle:

```logo
TO hexagon
  REPEAT 6 [FD 100 RT 60]  ; Draw a hexagon
END

TO hexagonalCirclePattern
  REPEAT 36 [  ; Repeat 36 times to make a full circle
    hexagon     ; Draw a hexagon
    RT 10       ; Rotate by 10 degrees after each hexagon to form a circular pattern
  ]
END
```

### Explanation:
- The `hexagonalCirclePattern` procedure uses `REPEAT 36` to draw 36 hexagons.
- After drawing each hexagon, the turtle turns by `10 degrees` (`RT 10`), which makes the hexagons rotate slightly and form a circular arrangement.

### 4. **Spiral Pattern of Hexagons**
You can also create a spiral pattern by gradually increasing the size of the hexagons and rotating after each one.

### Code for Spiral Pattern of Hexagons:

```logo
TO hexagon :size
  REPEAT 6 [FD :size RT 60]  ; Draw a hexagon with the given size
END

TO hexagonalSpiral
  REPEAT 36 [  ; Repeat 36 times to make the spiral
    hexagon 100  ; Draw a hexagon with an initial size of 100
    RT 10        ; Rotate by 10 degrees after each hexagon
    FD 10        ; Move forward slightly to create a spiral effect
    MAKE "size :size + 5  ; Gradually increase the size of the hexagons
  ]
END
```

### Explanation:
- The `hexagon` procedure now takes a parameter `:size`, which allows you to specify the size of the hexagon.
- The `hexagonalSpiral` procedure draws 36 hexagons in a spiral. After each hexagon:
  - The turtle turns 10 degrees (`RT 10`) to rotate the hexagon slightly.
  - The turtle moves forward 10 units (`FD 10`) to spread out the hexagons and create the spiral effect.
  - The size of the next hexagon is increased by 5 units (`MAKE "size :size + 5`).

### Summary:
These are some examples of how you can create patterns with hexagons in MSW Logo using the `REPEAT` primitive. You can create grid patterns, circular patterns, and spirals by adjusting the number of repetitions, angles, and distances between hexagons. You can also play with the size of the hexagons to create more complex and visually interesting designs.



***


***

## d.) To make patterns with square :



To create patterns with squares in MSW Logo, we can use the `REPEAT` primitive to draw a square and then repeat it in various arrangements. Below are a few examples of how to make different patterns using squares.

### 1. **Drawing a Single Square**
First, let's start by creating a procedure to draw a single square. Since a square has four sides, we can use `REPEAT 4` to repeat the movement four times.

### Code for Drawing a Single Square:

```logo
TO square
  REPEAT 4 [FD 100 RT 90]  ; Draw a square with 100 units per side
END
```

- `FD 100`: Move forward by 100 units.
- `RT 90`: Turn right by 90 degrees after each side of the square.

### 2. **Square Grid Pattern**
Next, let's create a grid pattern by arranging multiple squares in rows and columns.

### Code for Square Grid Pattern:

```logo
TO square
  REPEAT 4 [FD 100 RT 90]  ; Draw a square with 100 units per side
END

TO squareGrid
  REPEAT 5 [  ; Repeat 5 times for the rows
    REPEAT 5 [  ; Repeat 5 times for the columns
      square     ; Draw a square
      FD 120      ; Move forward by 120 units (width of the square + a small gap)
    ]
    BK 600        ; Move back to the beginning of the row (5 squares x 120 units)
    RT 90         ; Turn right 90 degrees to prepare for the next row
    FD 120        ; Move forward by 120 units (height of the square + a small gap)
    LT 90         ; Turn left 90 degrees to face the original direction
  ]
END
```

### Explanation:
- **`square` Procedure**: This draws a square with sides of length 100 units.
- **`squareGrid` Procedure**: The outer `REPEAT 5` loop creates 5 rows of squares, and the inner `REPEAT 5` loop creates 5 squares in each row.
- After drawing each square, the turtle moves forward by 120 units (`FD 120`), which includes the width of the square (100 units) plus a small gap.
- After finishing a row, the turtle moves backward by `600 units` (5 squares x 120 units) to the starting point of the row, then moves forward by `120 units` to start the next row.

### 3. **Square Pattern in a Circle**
In this example, squares are arranged in a circular pattern, each rotated slightly.

### Code for Square Pattern in a Circle:

```logo
TO square
  REPEAT 4 [FD 100 RT 90]  ; Draw a square with 100 units per side
END

TO squareCirclePattern
  REPEAT 36 [  ; Repeat 36 times (to complete a circle)
    square      ; Draw a square
    RT 10       ; Rotate by 10 degrees after each square to create the circular pattern
  ]
END
```

### Explanation:
- The `squareCirclePattern` procedure uses `REPEAT 36` to draw 36 squares in a circular pattern.
- After drawing each square, the turtle turns by `10 degrees` (`RT 10`), which arranges the squares in a circular formation.


---

### Summary:
These examples demonstrate how to create various patterns with squares using the `REPEAT` primitive in MSW Logo. You can create:
- A **grid of squares** arranged in rows and columns.
- A **circular pattern** of squares, where each square is slightly rotated.
- A **spiral pattern** of squares, with each square increasing in size and rotated.


Feel free to experiment with the size, angles, and number of repetitions to create even more complex and interesting patterns!

***


## Q. 2 Write the LOGO primitive to change :

## a.) The Pen Color
## b.) Screen Color
## c.) Pen Size
## d.) Flood Color 

In MSW Logo, you can change the pen color, screen color, pen size, and flood color using specific primitives. Here's how to use them:

### a) **Change the Pen Color**
To change the **pen color**, you can use the `SETPENCOLOR` primitive. You can specify the color by its name or using an RGB value.

- **Syntax**: 
  ```logo
  SETPENCOLOR <color>
  ```

- **Example**: To set the pen color to **red**:
  ```logo
  SETPENCOLOR "red
  ```

  Or, to use RGB values (e.g., setting the color to a shade of blue):
  ```logo
  SETPENCOLOR [0 0 255]  ; RGB values for blue
  ```

- **Common Colors**: You can use names like `"red"`, `"blue"`, `"green"`, `"yellow"`, `"black"`, etc., or RGB values in the format `[R G B]`, where R, G, and B are integers between 0 and 255.

### b) **Change the Screen Color**
To change the **background color** (screen color), you can use the `SETSCREENCOLOR` primitive.

- **Syntax**: 
  ```logo
  SETSCREENCOLOR <color>
  ```

- **Example**: To set the screen color (background) to **light blue**:
  ```logo
  SETSCREENCOLOR "lightblue
  ```

  Or, using RGB values:
  ```logo
  SETSCREENCOLOR [173 216 230]  ; RGB values for light blue
  ```

### c) **Change the Pen Size**
To change the **pen size** (the width of the lines the turtle draws), you can use the `PENSIZE` primitive.

- **Syntax**: 
  ```logo
  PENSIZE <size>
  ```

- **Example**: To set the pen size to 5 (a thicker line):
  ```logo
  PENSIZE 5
  ```

  Or, to set it to a very thin line:
  ```logo
  PENSIZE 1
  ```

### d) **Change the Flood Color**
To change the **flood color** (the color used when filling shapes), you can use the `SETFLOODCOLOR` primitive.

- **Syntax**: 
  ```logo
  SETFLOODCOLOR <color>
  ```

- **Example**: To set the flood color to **green**:
  ```logo
  SETFLOODCOLOR "green
  ```

  Or, using RGB values:
  ```logo
  SETFLOODCOLOR [0 255 0]  ; RGB values for green
  ```

---

### Summary of the Primitives:

- **`SETPENCOLOR <color>`**: Changes the pen color (line color).
- **`SETSCREENCOLOR <color>`**: Changes the screen (background) color.
- **`PENSIZE <size>`**: Changes the pen size (line thickness).
- **`SETFLOODCOLOR <color>`**: Changes the flood color (color used for filling shapes).

You can use these primitives to customize the appearance of your drawings and patterns in MSW Logo!


***

***

***

***
## Q.3. Which primitive is used to

### a.) exit from LOGO
### b.) clear the graphics on the screen
### c.) to make the Turtle turn left
### d.) to make the turtle move 200 pixels
### e.) to make the Turtle disappear
### f.) to make the Turtle reappear
### g.) To move the Turtle backwards 200 pixels
### h.) to turn 90 degree
### i.) to turn the Turtle 180 degrees

In MSW Logo, there are specific primitives for each of the tasks you've mentioned. Below is the list of the appropriate primitives for each action:

---

### a) **Exit from LOGO**
To **exit** from Logo (close the Logo environment), you can use the `QUIT` command.

- **Primitive**: `QUIT`

```logo
QUIT
```

---

### b) **Clear the graphics on the screen**
To **clear the screen** (remove all drawings), use the `CLEARSCREEN` or `CS` command.

- **Primitive**: `CLEARSCREEN` or `CS`

```logo
CLEARSCREEN
```

or

```logo
CS
```

---

### c) **Make the Turtle turn left**
To **turn the turtle left**, use the `LT` command (left turn).

- **Primitive**: `LT <angle>`

```logo
LT 90  ; Turn the turtle 90 degrees to the left
```

---

### d) **Make the Turtle move 200 pixels**
To **move the turtle forward** by a specified number of pixels, use the `FD` (forward) command.

- **Primitive**: `FD <distance>`

```logo
FD 200  ; Move the turtle 200 pixels forward
```

---

### e) **Make the Turtle disappear**
To **make the turtle disappear**, use the `HIDETURTLE` command.

- **Primitive**: `HIDETURTLE` or `HT`

```logo
HIDETURTLE
```

or

```logo
HT
```

---

### f) **Make the Turtle reappear**
To **make the turtle reappear**, use the `SHOWTURTLE` command.

- **Primitive**: `SHOWTURTLE` or `ST`

```logo
SHOWTURTLE
```

or

```logo
ST
```

---

### g) **Move the Turtle backwards 200 pixels**
To **move the turtle backwards**, use the `BK` (backward) command.

- **Primitive**: `BK <distance>`

```logo
BK 200  ; Move the turtle 200 pixels backward
```

---

### h) **Turn 90 degrees**
To **turn the turtle 90 degrees**, use the `RT` (right turn) or `LT` (left turn) command with 90 degrees.

- **Primitive**: `RT 90` or `LT 90`

```logo
RT 90  ; Turn the turtle 90 degrees to the right
```

or

```logo
LT 90  ; Turn the turtle 90 degrees to the left
```

---

### i) **Turn the Turtle 180 degrees**
To **turn the turtle 180 degrees**, you can use the `RT` or `LT` command with 180 degrees.

- **Primitive**: `RT 180` or `LT 180`

```logo
RT 180  ; Turn the turtle 180 degrees to the right
```

or

```logo
LT 180  ; Turn the turtle 180 degrees to the left
```

---

### Summary of Primitives:

- **`QUIT`**: Exit Logo.
- **`CLEARSCREEN` or `CS`**: Clear the screen.
- **`LT <angle>`**: Turn the turtle left by the specified angle.
- **`FD <distance>`**: Move the turtle forward by the specified distance (pixels).
- **`HIDETURTLE` or `HT`**: Make the turtle disappear.
- **`SHOWTURTLE` or `ST`**: Make the turtle reappear.
- **`BK <distance>`**: Move the turtle backward by the specified distance (pixels).
- **`RT <angle>` or `LT <angle>`**: Turn the turtle right or left by the specified angle.
  
These are the basic commands used to control the turtle and the graphics in MSW Logo!



***

***

***

***

## Q.4. Write the LOGO Primitive to make
### a. Hexagon
### b. Circle
### c. Octagon

To create shapes like a **Hexagon**, **Circle**, and **Octagon** in MSW Logo, you can use the `REPEAT` primitive to repeat a sequence of movements and turns that form each shape. Below are the LOGO primitives to draw each of these shapes:

---

### a) **Hexagon**
A **Hexagon** has 6 sides, and each interior angle is 120 degrees. To draw a hexagon, we repeat the forward movement and right turns 6 times.

#### LOGO Primitive to Draw a Hexagon:
```logo
TO hexagon
  REPEAT 6 [FD 100 RT 60]  ; Draw a hexagon with side length 100 units
END
```

- **Explanation**:
  - `FD 100`: Move forward by 100 units (length of each side of the hexagon).
  - `RT 60`: Turn right by 60 degrees after each side (because the interior angles of a hexagon are 120 degrees, so the turtle turns 60 degrees to create the shape).

---

### b) **Circle**
A **Circle** in Logo can be approximated by repeating small movements in a circular arc. Typically, you can use a high number of repetitions to get a smooth circle.

#### LOGO Primitive to Draw a Circle:
```logo
TO circle :radius
  REPEAT 360 [FD :radius RT 1]  ; Repeat 360 times for a smooth circle
END
```

- **Explanation**:
  - `FD :radius`: Move forward by the specified radius (which determines the size of the circle).
  - `RT 1`: Turn right by 1 degree after each step. This creates a smooth curve as the turtle moves forward 360 times (completing a full circle).

- If you want to use a specific radius, like `50`, you can call the procedure like this:
  ```logo
  circle 50  ; Draw a circle with a radius of 50 units
  ```

---

### c) **Octagon**
An **Octagon** has 8 sides, and each interior angle is 135 degrees. To draw an octagon, we repeat the forward movement and right turns 8 times.

#### LOGO Primitive to Draw an Octagon:
```logo
TO octagon
  REPEAT 8 [FD 100 RT 45]  ; Draw an octagon with side length 100 units
END
```

- **Explanation**:
  - `FD 100`: Move forward by 100 units (length of each side of the octagon).
  - `RT 45`: Turn right by 45 degrees after each side (because the interior angles of an octagon are 135 degrees, so the turtle turns 45 degrees to create the shape).

---

### Summary of Primitives:

- **Hexagon**: `REPEAT 6 [FD 100 RT 60]`
- **Circle**: `REPEAT 360 [FD :radius RT 1]`
- **Octagon**: `REPEAT 8 [FD 100 RT 45]`

These procedures will draw a hexagon, a circle, and an octagon using the basic `FD` (forward) and `RT` (right turn) commands in Logo. You can modify the size of each shape by adjusting the values of the distance (`FD`) or the number of repetitions.



***
### 5. **What is the shape of the LOGO Turtle?**

The default **LOGO Turtle** is usually represented as a **triangle** or a **small arrowhead** shape, pointing in the direction the turtle is currently facing. It is the cursor that draws the lines on the screen. However, the turtle's shape can be changed using the `SETHEADING` or `TURTLE` command, and you can also hide the turtle using `HIDETURTLE` (`HT`) to just see the lines being drawn.

### 6. **Where do we enter the LOGO commands or the Primitives?**

In **MSW Logo**, you enter commands and primitives in the **Command Center** or the **Input Area**. The Command Center is where you can type and execute individual commands or call procedures (primitives) that you've defined. 

- You can also define **procedures** (or **primitives**) in the input area by typing a block of code and then running it.
- Once a procedure is defined, you can call it in the Command Center by typing its name.

### 7. **Write the full form of:**

#### a) **CS**
**CS** stands for **ClearScreen**. It clears the drawing on the screen and places the turtle at the center of the screen.

```logo
CS  ; Clears the screen and resets the turtle's position
```

#### b) **FD**
**FD** stands for **Forward**. It moves the turtle forward by a specified number of steps or pixels.

```logo
FD 100  ; Move the turtle forward by 100 units
```

#### c) **BK**
**BK** stands for **Backward**. It moves the turtle backward by a specified number of steps or pixels.

```logo
BK 100  ; Move the turtle backward by 100 units
```

#### d) **ST**
**ST** stands for **ShowTurtle**. It makes the turtle reappear after it has been hidden using `HT`.

```logo
ST  ; Show the turtle (make it visible again)
```

#### e) **HT**
**HT** stands for **HideTurtle**. It hides the turtle so that only the drawings are visible.

```logo
HT  ; Hide the turtle
```

#### f) **LT**
**LT** stands for **LeftTurn**. It turns the turtle to the left by a specified number of degrees.

```logo
LT 90  ; Turn the turtle left by 90 degrees
```

#### g) **RT**
**RT** stands for **RightTurn**. It turns the turtle to the right by a specified number of degrees.

```logo
RT 90  ; Turn the turtle right by 90 degrees
```

---

### Summary of Full Forms:

- **CS**: ClearScreen
- **FD**: Forward
- **BK**: Backward
- **ST**: ShowTurtle
- **HT**: HideTurtle
- **LT**: LeftTurn
- **RT**: RightTurn

These commands allow you to control the turtle's movement, visibility, and actions within the MSW Logo environment.