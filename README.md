# Ex09 Event Registration Web Application
## Date:
07/12/2026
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
index.html


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>College Events</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="phone">
        <header class="home-header">
            <h1>COLLEGE EVENTS</h1>
            <p>Welcome to our College Event Portal</p>
        </header>

        <div class="home-content">
            <h2>Let's Celebrate!</h2>
            <p>Explore exciting events, showcase your talents and create memories.</p>

            <a href="events.html" class="main-button">
                EXPLORE EVENTS
            </a>
        </div>

        <footer>
            <p>© 2026 College Events</p>
        </footer>
    </div>

</body>
</html>


events.html


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Events</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="phone">

        <div class="events-header">
            <h1>EVENTS</h1>
        </div>

        <div class="events-card">
            <h2>OUR EVENTS</h2>

            <ul>
                <li>SOLO SINGING</li>
                <li>DANCING</li>
                <li>FASHION WALK</li>
                <li>HERO & HEROINE DAY</li>
                <li>RETRO DAY</li>
                <li>SPORTS EVENTS</li>
                <li>TRACK EVENTS</li>
            </ul>
        </div>

        <a href="registration.html" class="main-button">
            REGISTER NOW
        </a>

        <a href="index.html" class="back-link">Back to Home</a>

    </div>

</body>
</html>

registration.html


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Event Registration</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="phone">

        <h1 class="form-heading">
            EVENT REGISTRATION
            <br>
            FORM:
        </h1>

        <form action="thankyou.html" method="get">

            <div class="form-group">
                <label for="name">NAME</label>
                <input type="text" id="name" name="name"
                       placeholder="Enter your name" required>
            </div>

            <div class="form-group">
                <label for="gender">GENDER</label>
                <select id="gender" name="gender" required>
                    <option value="">Select Gender</option>
                    <option value="Male">Male</option>
                    <option value="Female">Female</option>
                    <option value="Other">Other</option>
                </select>
            </div>

            <div class="form-group">
                <label for="regno">REGISTER NO</label>
                <input type="text" id="regno" name="regno"
                       placeholder="Enter register number" required>
            </div>

            <div class="form-group">
                <label for="phone">PHONE NO</label>
                <input type="tel" id="phone" name="phone"
                       placeholder="Enter phone number"
                       pattern="[0-9]{10}" required>
            </div>

            <div class="form-group">
                <label for="department">DEPARTMENT</label>
                <input type="text" id="department" name="department"
                       placeholder="Enter department" required>
            </div>

            <button type="submit" class="register-button">
                REGISTER
            </button>

        </form>

        <a href="events.html" class="back-link">Back to Events</a>

    </div>

</body>
</html>

thankyou.html


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Thank You</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="phone thankyou-page">

        <h1 class="thankyou-heading">
            THANK<br>YOU!
        </h1>

        <h2 class="contact-heading">CONTACT:</h2>

        <div class="contact-details">
            <p><strong>Hariharan.A</strong></p>

            <p>
                <a href="mailto:hariharana59@gmail.com">
                    hariharana59@gmail.com
                </a>
            </p>

            <p>
                <a href="tel:9360167882">9360167882</a>
            </p>
        </div>

        <a href="index.html" class="main-button">
            BACK TO HOME
        </a>

    </div>

</body>
</html>

style.css


/* COMMON STYLING */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: #eeeeee;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    padding: 15px;
}

.phone {
    width: 360px;
    min-height: 640px;
    background: linear-gradient(135deg, #f8c9df, #d6d5ff);
    padding: 25px;
    position: relative;
    overflow: hidden;
    border-radius: 15px;
    box-shadow: 0 5px 20px rgba(0,0,0,0.15);
}

/* HOME PAGE - SS1 */

.home-header {
    text-align: center;
    margin-top: 80px;
}

.home-header h1 {
    font-size: 28px;
    color: #8b286f;
}

.home-header p {
    margin-top: 15px;
    font-size: 14px;
}

.home-content {
    margin-top: 100px;
    text-align: center;
}

.home-content h2 {
    color: #a53080;
    font-size: 27px;
}

.home-content p {
    margin: 20px 0;
    line-height: 1.6;
}

.main-button {
    display: inline-block;
    background-color: #fb6e6e;
    color: black;
    text-decoration: none;
    padding: 12px 20px;
    border-radius: 8px;
    font-weight: bold;
    margin-top: 20px;
}

.home-header + .home-content + footer {
    position: absolute;
    bottom: 20px;
    left: 0;
    width: 100%;
    text-align: center;
}

/* EVENTS PAGE - SS2 */

.events-header {
    margin-top: 60px;
    margin-left: 10px;
}

.events-header h1 {
    display: inline-block;
    background-color: #fb6e6e;
    padding: 8px 25px;
    border: 1px solid black;
    font-family: Georgia, serif;
    font-size: 24px;
}

.events-card {
    background-color: #d681dd;
    width: 230px;
    margin: 65px auto 0;
    padding: 20px;
    min-height: 300px;
}

.events-card h2 {
    text-align: center;
    margin-bottom: 20px;
    font-size: 19px;
}

.events-card ul {
    padding-left: 15px;
}

.events-card li {
    font-style: italic;
    font-size: 14px;
    margin-bottom: 17px;
}

.events-card + .main-button {
    display: table;
    margin: 20px auto 0;
}

.back-link {
    display: block;
    text-align: center;
    margin-top: 15px;
    color: #222;
}

/* REGISTRATION PAGE - SS3 */

.form-heading {
    font-size: 23px;
    font-style: italic;
    margin: 15px 0 25px;
    color: black;
}

form {
    width: 100%;
}

.form-group {
    margin-bottom: 18px;
}

.form-group label {
    display: block;
    font-size: 15px;
    font-style: italic;
    font-weight: bold;
    margin-bottom: 6px;
}

.form-group input,
.form-group select {
    width: 100%;
    height: 38px;
    border: 1px solid black;
    background-color: #ffffff;
    padding: 8px;
    border-radius: 5px;
    font-size: 13px;
}

.register-button {
    display: block;
    margin: 25px auto 0;
    padding: 12px 25px;
    background-color: #0047ff;
    color: white;
    border: none;
    font-size: 17px;
    font-weight: bold;
    border-radius: 5px;
    cursor: pointer;
}

/* THANK YOU PAGE - SS4 */

.thankyou-page {
    background: linear-gradient(135deg, #f9d1ed, #e1d2ff);
}

.thankyou-heading {
    font-size: 48px;
    font-style: italic;
    font-weight: 300;
    color: #fa00ff;
    margin: 45px 0 65px 20px;
}

.contact-heading {
    font-size: 30px;
    color: #de0db0;
    margin-bottom: 35px;
}

.contact-details {
    margin-left: 25px;
}

.contact-details p {
    font-size: 18px;
    font-weight: bold;
    margin-bottom: 25px;
    overflow-wrap: anywhere;
}

.contact-details a {
    color: black;
    text-decoration: none;
}

.thankyou-page .main-button {
    margin-top: 35px;
}

/* MOBILE RESPONSIVE */

@media (max-width: 400px) {
    body {
        padding: 0;
    }

    .phone {
        width: 100%;
        border-radius: 0;
    }
}

```

## OUTPUT:


<img width="1732" height="908" alt="f1" src="https://github.com/user-attachments/assets/6a9a3a53-2efa-4be3-b9b2-e4c3b15640bd" />
<img width="1630" height="897" alt="f2" src="https://github.com/user-attachments/assets/52a40d1b-561a-46bf-a2a4-f843a1d40d03" />
<img width="1599" height="886" alt="f3" src="https://github.com/user-attachments/assets/a175d5c3-0f79-429f-b979-70e1efee4589" />
<img width="1382" height="887" alt="f4" src="https://github.com/user-attachments/assets/32356ec1-a3da-44f4-8727-d52aa8bd99d4" />


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
