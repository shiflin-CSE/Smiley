# Ex07 Smiley Drawing using HTML5 Canvas
## Date:19/12/2026
## name: Shiflin dhishani s 
## reg no: 26002292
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
''' python
<!DOCTYPE html>
<html>
<head>
    <title>Happy Face Design</title>

    <style>

        body {
            background-color: #F3E8FF;
            font-family: Arial, sans-serif;
            text-align: center;
            margin: 0;
            padding: 20px;
        }

        h1 {
            color: #6C3483;
            font-size: 38px;
            margin-bottom: 25px;
        }

        .container {
            width: 80%;
            height: 550px;
            margin: auto;
            background-color: white;
            border: 3px solid #D7BDE2;
            border-radius: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            box-shadow: 0 5px 20px rgba(80, 30, 100, 0.15);
        }

        .face {
            width: 400px;
            height: 400px;
            background-color: #FF8FC7;
            border: 6px solid #512E5F;
            border-radius: 50%;
            position: relative;
            box-shadow: 0 8px 15px rgba(0,0,0,0.2);
        }

        .eye {
            width: 40px;
            height: 40px;
            background-color: #512E5F;
            border-radius: 50%;
            position: absolute;
            top: 115px;
        }

        .left-eye {
            left: 95px;
        }

        .right-eye {
            right: 95px;
        }

        .mouth {
            width: 180px;
            height: 90px;
            border-bottom: 9px solid #512E5F;
            border-radius: 0 0 100px 100px;
            position: absolute;
            bottom: 95px;
            left: 50%;
            transform: translateX(-50%);
        }

        .student {
            color: #512E5F;
            font-size: 17px;
            font-weight: bold;
            line-height: 1.8;
            margin-top: 25px;
        }

    </style>
</head>

<body>

    <h1>Happy Face Design</h1>

    <div class="container">

        <div class="face">

            <div class="eye left-eye"></div>

            <div class="eye right-eye"></div>

            <div class="mouth"></div>

        </div>

    </div>

    <div class="student">

        <p>Student Name: R. KEERTHIKA</p>

        <p>Register Number: 26011835</p>

        <p>© 2026 Happy Face Design</p>

    </div>

</body>
</html>
''''


## OUTPUT

<img width="732" height="740" alt="Screenshot 2026-12-19 125458" src="https://github.com/user-attachments/assets/9af48233-597e-4127-9bc3-ece3719041e5" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
