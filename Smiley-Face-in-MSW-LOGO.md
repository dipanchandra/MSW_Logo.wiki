Creating a **smiley face** in **MSW Logo** involves drawing several geometric shapes: a large circle for the face, smaller circles for the eyes, and a curved line for the mouth. Here's how to do it step by step using MSW Logo's drawing commands.

### Step-by-Step Instructions to Draw a Smiley Face in MSW Logo:

1. **Draw the Face (Circle)**:
   - We'll start by drawing a large circle for the face using the `REPEAT` primitive to make a smooth circular shape.

2. **Draw the Eyes (Smaller Circles)**:
   - We'll use the `REPEAT` primitive again to create two smaller circles for the eyes.

3. **Draw the Smile (Curved Line)**:
   - We'll draw the smile as a half-circle using the `REPEAT` primitive to create a curved effect.

### MSW Logo Code for Smiley Face:

```logo
; Clear the screen and set the pen color for drawing
CLEARSCREEN
SETPENCOLOR "black

; Draw the face (large circle)
TO face
  SETPENCOLOR "yellow  ; Set the color of the face to yellow
  REPEAT 360 [FD 1 RT 1]  ; Draw a circle with a radius of 50 units
END

; Draw the left eye (small circle)
TO leftEye
  SETPENCOLOR "white  ; Set color for the left eye
  PENUP
  SETXY -15 60  ; Position the turtle at the left eye's center
  PENDOWN
  REPEAT 360 [FD 0.1 RT 1]  ; Draw the left eye with radius 10 units
END

; Draw the right eye (small circle)
TO rightEye
  SETPENCOLOR "white  ; Set color for the right eye
  PENUP
  SETXY 15 60  ; Position the turtle at the right eye's center
  PENDOWN
  REPEAT 360 [FD 0.1 RT 1]  ; Draw the right eye with radius 10 units
END

; Draw the smile (half-circle)
TO smile
  SETPENCOLOR "black  ; Set color for the smile
  PENUP
  SETXY -20 20  ; Position the turtle at the starting point of the smile
  PENDOWN
  RT 90  ; Face the turtle downwards
  REPEAT 180 [FD 0.5 RT 1]  ; Draw a half-circle for the smile
END

; Call the drawing procedures to make the smiley face
face
leftEye
rightEye
smile
```

### Explanation of the Code:

1. **`face` Procedure**:
   - This draws the large circle representing the face. The `REPEAT 360` loop moves the turtle forward by 1 unit and turns it by 1 degree each time, resulting in a full circle.
   - We set the pen color to **yellow** for the face.

2. **`leftEye` Procedure**:
   - This draws the left eye as a small circle with a radius of 10 units. The turtle is positioned at the coordinate `(-15, 60)` for the center of the left eye.
   - The pen color is set to **white** to fill the eye with white color.

3. **`rightEye` Procedure**:
   - This procedure draws the right eye, which is also a small circle with a radius of 10 units. It is positioned at the coordinate `(15, 60)` for the center of the right eye.
   - The pen color is set to **white** again for the right eye.

4. **`smile` Procedure**:
   - This draws the smile as a half-circle. The turtle is positioned at `(-20, 20)` and faces down using `RT 90` to start drawing the curve.
   - The `REPEAT 180` loop moves the turtle forward by 0.5 units and turns it by 1 degree for 180 iterations to create the smile.

### Running the Code:

1. Open **MSW Logo**.
2. Copy and paste the **entire code** into the **Command Center** of MSW Logo.
3. Press **Enter** to run the code and watch the smiley face being drawn on the screen.

### Customizing the Smiley Face:
- You can **resize** the face and eyes by changing the radius values in the `REPEAT` loops.
- You can **change colors** by modifying the `SETPENCOLOR` values. For example, use `"red"` for the eyes or `"blue"` for the face.

### Result:
Once you run the code, you will see a **smiley face** with a yellow circle for the face, two white circles for the eyes, and a curved black line for the smile!

Enjoy drawing your smiley face in MSW Logo! 😊