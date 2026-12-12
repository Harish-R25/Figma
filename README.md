# Ex09 Event Registration Web Application
## Date:11/12/2026
## REFERENCE.NO:26004102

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
~~~

<!DOCTYPE html>
<html>
<head>
    <title>Event Registration Form</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #d8c5ff, #eee8ff);
            padding: 30px 15px;
        }

        .container {
            width: 100%;
            max-width: 550px;
            background: white;
            margin: auto;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.15);
        }

        h1 {
            text-align: center;
            color: #6c4ab6;
            margin-bottom: 10px;
        }

        .subtitle {
            text-align: center;
            color: #777;
            margin-bottom: 25px;
        }

        label {
            display: block;
            margin: 15px 0 7px;
            font-weight: bold;
            color: #333;
        }

        input, select, textarea {
            width: 100%;
            padding: 12px;
            border: 1px solid #ccc;
            border-radius: 7px;
            font-size: 14px;
        }

        input:focus, select:focus, textarea:focus {
            outline: none;
            border-color: #6c4ab6;
        }

        .radio-group {
            margin-top: 10px;
        }

        .radio-group label {
            display: inline-block;
            font-weight: normal;
            margin-right: 20px;
        }

        .radio-group input {
            width: auto;
            margin-right: 5px;
        }

        button {
            width: 100%;
            padding: 14px;
            margin-top: 25px;
            background: #6c4ab6;
            color: white;
            border: none;
            border-radius: 7px;
            font-size: 16px;
            cursor: pointer;
        }

        button:hover {
            background: #50328f;
        }

        .footer {
            text-align: center;
            margin-top: 20px;
            color: #888;
            font-size: 13px;
        }
    </style>
</head>

<body>

<div class="container">

    <h1>Event Registration</h1>

    <p class="subtitle">
        Join us and be part of an exciting experience!
    </p>

    <form action="#" method="post">

        <label>Full Name</label>
        <input type="text" placeholder="Enter your full name" required>

        <label>Email Address</label>
        <input type="email" placeholder="Enter your email" required>

        <label>Phone Number</label>
        <input type="tel" placeholder="Enter your phone number" required>

        <label>College Name</label>
        <input type="text" placeholder="Enter your college name">

        <label>Department</label>
        <select required>
            <option value="">Select Department</option>
            <option>Computer Science</option>
            <option>Information Technology</option>
            <option>Electrical Engineering</option>
            <option>Electronics Engineering</option>
            <option>Mechanical Engineering</option>
        </select>

        <label>Year of Study</label>
        <select required>
            <option value="">Select Year</option>
            <option>First Year</option>
            <option>Second Year</option>
            <option>Third Year</option>
            <option>Fourth Year</option>
        </select>

        <label>Select Event</label>
        <select required>
            <option value="">Choose an Event</option>
            <option>Technical Workshop</option>
            <option>Paper Presentation</option>
            <option>Web Design Competition</option>
            <option>Quiz Competition</option>
            <option>Coding Contest</option>
        </select>

        <label>Participation Type</label>

        <div class="radio-group">
            <label>
                <input type="radio" name="type" value="Individual" required>
                Individual
            </label>

            <label>
                <input type="radio" name="type" value="Team">
                Team
            </label>
        </div>

        <label>Special Requirements</label>
        <textarea rows="4"
        placeholder="Enter any special requirements"></textarea>

        <button type="submit">Register Now</button>

    </form>

    <div class="footer">
        Thank you for your interest!
    </div>

</div>

</body>
</html>
~~~

## OUTPUT:
<img width="1917" height="1078" alt="Screenshot 2026-12-12 192555" src="https://github.com/user-attachments/assets/393c4803-e417-46ba-bd05-273fc49fce25" />


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
