# Ex09 Event Registration Web Application
## Date:20.12.2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
```
<!DOCTYPE html>
<html>
<head>
    <title>Sports Fest UI</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: #eaf0f8;
            padding: 40px 20px;
        }

        .container {
            display: flex;
            justify-content: center;
            gap: 25px;
            flex-wrap: wrap;
        }

        .phone {
            width: 240px;
            height: 540px;
            border: 6px solid #101828;
            border-radius: 30px;
            overflow: hidden;
            background: linear-gradient(145deg, #0875c9, #001638 75%);
            color: white;
            padding: 20px 14px;
            text-align: center;
            position: relative;
            box-shadow: 0 8px 20px #9ba9ba;
        }

        .phone::before {
            content: "";
            position: absolute;
            width: 130px;
            height: 130px;
            background: #ffb000;
            opacity: 0.9;
            transform: rotate(45deg);
            right: -100px;
            top: -85px;
        }

        .phone::after {
            content: "";
            position: absolute;
            width: 160px;
            height: 12px;
            background: #ff9d00;
            transform: rotate(-35deg);
            right: -90px;
            bottom: 20px;
        }

        .logo {
            font-size: 65px;
            margin-top: 45px;
        }

        h1 {
            font-size: 30px;
            font-weight: 900;
            font-style: italic;
            margin-top: 15px;
            text-shadow: 2px 3px 3px #00152e;
        }

        h2 {
            font-size: 25px;
            font-weight: 900;
            font-style: italic;
            margin: 25px 0;
        }

        .yellow {
            color: #ffbd00;
        }

        .tagline {
            font-weight: bold;
            margin-top: 20px;
        }

        .players {
            font-size: 40px;
            margin-top: 65px;
        }

        button {
            width: 100%;
            padding: 12px;
            border: none;
            border-radius: 25px;
            background: #ffbd00;
            color: #071c3a;
            font-weight: bold;
            font-size: 16px;
            margin-top: 12px;
        }

        .outline {
            background: transparent;
            color: white;
            border: 2px solid white;
        }

        .sports-title {
            margin-top: 25px;
            line-height: 1.2;
        }

        .sport {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: white;
            color: #09274c;
            padding: 10px 12px;
            margin: 9px 0;
            border-radius: 18px;
            font-weight: bold;
            font-size: 14px;
        }

        .sport span:first-child {
            font-size: 23px;
        }

        .ball {
            font-size: 75px;
            margin-top: 10px;
            text-align: left;
        }

        .form-title {
            margin-top: 18px;
            font-size: 23px;
        }

        .form {
            background: white;
            color: #102c4d;
            padding: 13px;
            border-radius: 17px;
            text-align: left;
            margin-top: 25px;
        }

        label {
            display: block;
            font-size: 12px;
            font-weight: bold;
            margin-top: 8px;
        }

        input, select {
            width: 100%;
            padding: 8px;
            border: 1px solid #ddd;
            border-radius: 7px;
            margin-top: 4px;
            font-size: 11px;
        }

        .form button {
            margin-top: 12px;
            padding: 10px;
        }

        .check {
            width: 90px;
            height: 90px;
            background: #20c75a;
            border-radius: 50%;
            margin: 55px auto 25px;
            font-size: 65px;
            line-height: 90px;
            font-weight: bold;
        }

        .thank-title {
            font-size: 30px;
            margin-top: 20px;
        }

        .message {
            margin-top: 35px;
            line-height: 1.5;
            font-size: 14px;
        }

        .winner {
            font-size: 85px;
            margin-top: 65px;
        }

    </style>
</head>

<body>

<div class="container">

    <!-- SCREEN 1: HOME -->

    <div class="phone">

        <div class="logo">🏆</div>

        <h1>SPORTS<br><span class="yellow">FEST</span></h1>

        <p class="tagline">PLAY • COMPETE • WIN</p>

        <div class="players">🏃🏻‍♂️ 🏃🏻‍♂️ 🏃🏻‍♂️</div>

        <button>LOGIN</button>
        <button class="outline">REGISTER</button>

    </div>


    <!-- SCREEN 2: SPORTS SELECTION -->

    <div class="phone">

        <h2 class="sports-title">
            CHOOSE YOUR<br>
            <span class="yellow">SPORT</span>
        </h2>

        <div class="sport">
            <span>🏏</span> Cricket <span>❯</span>
        </div>

        <div class="sport">
            <span>⚽</span> Football <span>❯</span>
        </div>

        <div class="sport">
            <span>🏐</span> Volleyball <span>❯</span>
        </div>

        <div class="sport">
            <span>🏀</span> Basketball <span>❯</span>
        </div>

        <div class="sport">
            <span>🏸</span> Badminton <span>❯</span>
        </div>

        <div class="sport">
            <span>👟</span> Athletics <span>❯</span>
        </div>

        <div class="ball">⚽</div>

    </div>


    <!-- SCREEN 3: REGISTRATION -->

    <div class="phone">

        <h2 class="form-title">
            EVENT<br>
            <span class="yellow">REGISTRATION</span>
        </h2>

        <div class="form">

            <label>Name</label>
            <input type="text" placeholder="Enter your name">

            <label>Email</label>
            <input type="email" placeholder="Enter your email">

            <label>Phone Number</label>
            <input type="tel" placeholder="Enter your phone number">

            <label>College</label>
            <input type="text" placeholder="Enter your college">

            <label>Select Sport</label>
            <select>
                <option>Choose a sport</option>
                <option>Cricket</option>
                <option>Football</option>
                <option>Volleyball</option>
                <option>Basketball</option>
                <option>Badminton</option>
                <option>Athletics</option>
            </select>

            <button type="button">SUBMIT</button>

        </div>

    </div>


    <!-- SCREEN 4: THANK YOU -->

    <div class="phone">

        <div class="check">✓</div>

        <h1 class="thank-title">THANK YOU!</h1>

        <div style="color:#ffbd00; font-size:30px;">
            ━━━━━━━━━
        </div>

        <p class="message">
            Your registration has been
            completed successfully.
        </p>

        <div class="winner">🏆</div>

    </div>

</div>

</body>
</html>

```

## OUTPUT:
![alt text](<Screenshot 2026-12-20 081027-1.png>)
## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
