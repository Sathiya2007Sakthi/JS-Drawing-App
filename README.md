# Ex07 Smiley Drawing using HTML5 Canvas
## Date:
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>JS Drawing</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h2>JavaScript Drawing Application</h2>

  <div class="controls">
    <label for="shape">Shape:</label>
    <select id="shape">
  <option value="freehand">Freehand</option>
  <option value="line">Line</option>
  <option value="rectangle">Rectangle</option>
  <option value="circle">Circle</option>
</select>
    <button id="clearBtn">Clear</button>
  </div>

  <canvas id="canvas" width="700" height="450"></canvas>

  <script src="script.js"></script>
</body>
</html>

## OUTPUT

![alt text]({C66C3A4E-1FB9-4C96-991F-5579EF9A128E}.png)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
