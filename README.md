# Ex07 Smiley Drawing using HTML5 Canvas
## Date:15/12/2026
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
<!DOCTYPE html>
<html>
<head>
    <title>Smiley Face Drawing</title>

    <style>
        body {
            margin: 0;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background-color: lightblue;
        }

        .face {
            width: 250px;
            height: 250px;
            background-color: yellow;
            border: 4px solid black;
            border-radius: 50%;
            position: relative;
        }

        /* Eyes */
        .eye {
            width: 25px;
            height: 35px;
            background-color: black;
            border-radius: 50%;
            position: absolute;
            top: 65px;
        }

        .left-eye {
            left: 60px;
        }

        .right-eye {
            right: 60px;
        }

        /* Smile */
        .mouth {
            width: 120px;
            height: 60px;
            border-bottom: 8px solid black;
            border-radius: 0 0 50% 50%;
            position: absolute;
            bottom: 55px;
            left: 65px;
        }

    </style>
</head>

<body>

    <div class="face">
        <div class="eye left-eye"></div>
        <div class="eye right-eye"></div>
        <div class="mouth"></div>
    </div>

</body>
</html>
```


## OUTPUT

<img width="1053" height="523" alt="image" src="https://github.com/user-attachments/assets/7d0da1da-0b4e-495a-9b39-17646d5755da" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
