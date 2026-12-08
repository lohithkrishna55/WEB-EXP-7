# Ex07 Smiley Drawing using HTML5 Canvas
## Date:08/12/2026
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
```

index7.html:

<!DOCTYPE html>
<html>
<head>
    <title>Smiley Face</title>
    <link rel="stylesheet" href="style7.css">
</head>
<body>
    <canvas id="myCanvas" width="300" height="350"></canvas>
    <script src="Script7.js"></script>
</body>
</html>

style7.css:

body 
{
    text-align: center;
   
}
canvas 
{
    background-color: white;
    border: 1px solid black;
}


Script7.js:


var c = document.getElementById("myCanvas");
var ctx = c.getContext("2d");
ctx.beginPath();
ctx.arc(150, 140, 120, 0, 2 * Math.PI);
ctx.fillStyle = "orangered";
ctx.fill();
ctx.beginPath();
ctx.arc(110, 130, 14, 0, 2 * Math.PI);
ctx.fillStyle = "black";
ctx.fill();
ctx.beginPath();
ctx.arc(190, 130, 14, 0, 2 * Math.PI);
ctx.fill();
ctx.strokeStyle = "black";
ctx.lineWidth = 10;
ctx.beginPath();
ctx.moveTo(80, 90);
ctx.lineTo(135, 115);
ctx.moveTo(220, 90);
ctx.lineTo(165, 115);
ctx.stroke();
ctx.beginPath();
ctx.arc(150, 215, 45, 1.15 * Math.PI, 1.85 * Math.PI);
ctx.stroke();
ctx.font = "bold 18px Arial";
ctx.textAlign = "center";
ctx.fillText("LOHITH KRISHNA S - (26007644)", 150, 290);

```

## OUTPUT

<img width="1920" height="1080" alt="Screenshot 2026-12-08 155851" src="https://github.com/user-attachments/assets/40f78e32-281a-41d0-8564-643b39dd017f" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
