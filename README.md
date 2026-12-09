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
```
<style>
    body {
        font-family: Arial;
        text-align: center;
        background-color: lightblue;
    }

    h1 {
        color: darkblue;
    }

    .tools {
        margin: 20px;
    }

    canvas {
        background-color: white;
        border: 2px solid black;
        cursor: crosshair;
    }

    button, input {
        margin: 5px;
        padding: 8px;
    }
</style>
```
My Drawing Application:
```
Color:
<input type="color" id="color" value="#000000">

Brush Size:
<input type="range" id="size" min="1" max="30" value="5">

<button onclick="erase()">Eraser</button>
<button onclick="clearCanvas()">Clear</button>
```


## OUTPUT
<img width="1037" height="702" alt="Screenshot 2026-12-09 182822" src="https://github.com/user-attachments/assets/2970570a-a8c3-4a64-9f8a-af427ecd476d" />




## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
