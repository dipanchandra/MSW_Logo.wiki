
## Try the following codes and write them in your notebook :



### **1. Write a Logo repeat primitive **

**a.) To make a pattern using circles **

In MSW Logo, you can use the REPEAT primitive to repeat a set of commands multiple times, which is perfect for creating patterns. To create a pattern using circles, you'll need to use the CIRCLE command to draw a circle, and then use REPEAT to repeat the drawing of circles in a circular pattern.

Here's how you can write a MSW Logo program that uses the REPEAT primitive to make a pattern using circles:

` `
`TO pattern`
` `
  `REPEAT 36 [  ; Repeat the following 36 times (360 degrees / 10 degrees)`
` `
    `CIRCLE 50  ; Draw a circle with radius 50`
` `
    `RT 10      ; Turn right by 10 degrees to create a circular pattern`
` `
  `]`
` `
`END`
` `

**Explanation**:


REPEAT 36: This repeats the block of commands inside the square brackets 36 times. Since 360 degrees (a full circle) divided by 10 degrees (the turn angle) equals 36, this will make the circles form a circular pattern.

CIRCLE 50: Draws a circle with a radius of 50.

RT 10: After drawing each circle, it rotates the turtle by 10 degrees to the right, so that each subsequent circle is placed slightly rotated from the previous one.

To run the pattern, type pattern in the command line of MSW Logo, and you will see a pattern of 36 circles arranged in a circular design.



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

### Summary:
These are just a few examples of how you can create various patterns with rectangles using the `REPEAT` primitive in MSW Logo. You can adjust the number of repetitions, the size of the rectangles, the angles, and the movement distance to create more complex and interesting patterns. Have fun experimenting with these concepts!
