
## Try the following codes and write them in your notebook :



1. Write a Logo repeat primitive 

a.) To make a pattern using circles 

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

**or**


