# Lifetimefitness.
It is a gym and fitness website that provides information about gym facilities, workout programs, and membership plans. It includes a BMI and calorie calculator, an interactive gym registration form, and different workout options. The website features a dark-themed design with green highlights and is developed using HTML, CSS, and JavaScript.
<!DOCTYPE html>
<html>
<head>
    <title>LifetimeFitness</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background-color: black;
            color: white;
        }

        nav {
            background-color: dimgray;
            padding: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        nav h2 {
            color: lime;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 15px;
            font-weight: bold;
        }

        nav a:hover {
            color: lime;
        }

        .home {
            text-align: center;
            padding: 80px 20px;
            background-color: darkslategray;
        }

        .home h1 {
            font-size: 40px;
            margin-bottom: 15px;
        }

        .home span {
            color: lime;
        }

        .home p {
            color: lightgray;
            margin-bottom: 25px;
            font-size: 18px;
        }

        section {
            padding: 50px 20px;
            text-align: center;
        }

        section h2 {
            margin-bottom: 30px;
            color: lime;
            font-size: 28px;
        }

        .container {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
        }

        .box {
            background-color: darkslategray;
            width: 280px;
            padding: 25px;
            border: 2px solid lime;
            border-radius: 10px;
            text-align: left;
        }

        .box h3 {
            color: lime;
            margin-bottom: 10px;
        }

        .box p {
            color: lightgray;
            margin-bottom: 15px;
            line-height: 1.5;
        }

        .btn, button {
            background-color: lime;
            color: black;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            text-decoration: none;
            font-weight: bold;
            font-size: 15px;
            display: inline-block;
        }

        .btn:hover, button:hover {
            background-color: red;
            color: white;
        }

        .calculator, .form-container {
            background-color: darkslategray;
            max-width: 500px;
            margin: 0 auto;
            padding: 30px;
            border-radius: 10px;
            text-align: left;
        }

        label {
            display: block;
            margin-bottom: 5px;
            color: lightgray;
        }

        input, select {
            width: 100%;
            padding: 10px;
            margin-bottom: 15px;
            background-color: black;
            color: white;
            border: 1px solid gray;
            border-radius: 5px;
        }

        .radio-group {
            margin-bottom: 15px;
            color: lightgray;
        }

        .radio-group input {
            width: auto;
            margin-right: 5px;
            margin-left: 10px;
        }

        .radio-group input:first-child {
            margin-left: 0;
        }

        .checkbox-label {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 15px;
            color: lightgray;
            font-size: 14px;
        }

        .checkbox-label input {
            width: auto;
            margin-bottom: 0;
        }

        .row {
            display: flex;
            gap: 10px;
        }

        .row div {
            flex: 1;
        }

        #result {
            color: lime;
            margin-top: 20px;
            font-size: 16px;
            line-height: 1.6;
        }

        footer {
            background-color: dimgray;
            text-align: center;
            padding: 20px;
            color: white;
            margin-top: 30px;
        }

        @media (max-width: 700px) {
            nav {
                flex-direction: column;
                gap: 15px;
            }
            .row {
                flex-direction: column;
                gap: 0;
            }
        }
    </style>
</head>
<body>

    <nav>
        <h2>LifetimeFitness</h2>
        <div>
            <a href="#home">Home</a>
            <a href="#facilities">Facilities</a>
            <a href="#fees">Plans</a>
            <a href="#calculator">Calculator</a>
            <a href="#register">Join</a>
        </div>
    </nav>

    <div class="home" id="home">
        <h1>BUILD YOUR <span>BEST SELF</span></h1>
        <p>Train hard, stay healthy, and become better every single day.</p>
        <a href="#register" class="btn">Join Our Gym</a>
    </div>

    <section id="facilities">
        <h2>Facilities & Programs</h2>
        <div class="container">
            <div class="box">
                <h3>Weight Training</h3>
                <p>Equipped with dumbbells, barbells, and heavy-duty machines to build muscle mass.</p>
            </div>
            <div class="box">
                <h3>Cardio Zone</h3>
                <p>Modern treadmills and cycling machines to boost stamina and burn calories.</p>
            </div>
            <div class="box">
                <h3>Weight Loss</h3>
                <p>Targeted cardio and workout routines for steady weight management.</p>
            </div>
        </div>
    </section>

    <section id="fees">
        <h2>Membership Plans</h2>
        <div class="container">
            <div class="box">
                <h3>Monthly Plan</h3>
                <p><b>Rs. 1,000 / month</b><br><br>Full access to gym equipment and facilities during opening hours.</p>
                <a href="#register" class="btn">Join Now</a>
            </div>
            <div class="box">
                <h3>Yearly Plan</h3>
                <p><b>Rs. 8,000 / year</b><br><br>Full gym access plus basic fitness guidance and trainer support.</p>
                <a href="#register" class="btn">Join Now</a>
            </div>
        </div>
    </section>

    <section id="calculator">
        <h2>Fitness Calculator</h2>
        <div class="calculator">
            <label>Age:</label>
            <input type="number" id="age" placeholder="Enter your age (18-120)">
            
            <label>Gender:</label>
            <select id="gender">
                <option value="">Select Gender</option>
                <option value="male">Male</option>
                <option value="female">Female</option>
            </select>
            
            <label>Weight (in KG):</label>
            <input type="number" id="weight" placeholder="e.g. 65">
            
            <label>Height (in CM):</label>
            <input type="number" id="height" placeholder="e.g. 175">
            
            <label>Activity Level:</label>
            <select id="activity">
                <option value="">Choose Activity Level</option>
                <option value="1.2">No Exercise</option>
                <option value="1.55">Moderate Exercise</option>
                <option value="1.9">Very Heavy Exercise</option>
            </select>
            
            <button onclick="calculate()">Calculate Report</button>
            <div id="result"></div>
        </div>
    </section>

    <section id="register">
        <h2>Join LifetimeFitness</h2>
        <form class="form-container" id="myForm" onsubmit="register(event)">
            <div class="row">
                <div>
                    <label>First Name:</label>
                    <input type="text" id="firstName" placeholder="First Name" required>
                </div>
                <div>
                    <label>Last Name:</label>
                    <input type="text" id="lastName" placeholder="Last Name" required>
                </div>
            </div>
            
            <label>Email ID:</label>
            <input type="email" id="email" placeholder="example@gmail.com" required>
            
            <label>Phone Number:</label>
            <input type="tel" id="phone" placeholder="10 digit mobile number" pattern="[0-9]{10}" required>

            <label>Date of Birth:</label>
            <input type="date" id="dob" required>

            <label>Gender:</label>
            <div class="radio-group">
                <input type="radio" name="genderChoice" value="Male" required> Male
                <input type="radio" name="genderChoice" value="Female"> Female
            </div>
            
            <label>Select Plan:</label>
            <select id="plan" required>
                <option value="">Choose Membership Plan</option>
                <option>Monthly - Rs. 1000</option>
                <option>Yearly - Rs. 8000</option>
            </select>

            <label>Preferred Workout Timing:</label>
            <select id="timing" required>
                <option value="">Select Time Slot</option>
                <option>Morning (6:00 AM - 10:00 AM)</option>
                <option>Evening (4:00 PM - 9:00 PM)</option>
            </select>

            <label class="checkbox-label">
                <input type="checkbox" required> I agree to the gym rules and terms & conditions.
            </label>
            
            <button type="submit">Submit Registration</button>
        </form>
    </section>

    <footer>
        <p>&copy; 2026 LifetimeFitness. Made for Web Tech Lab Project.</p>
    </footer>

    <script>
        function calculate() {
            var age = Number(document.getElementById("age").value);
            var gender = document.getElementById("gender").value;
            var weight = Number(document.getElementById("weight").value);
            var height = Number(document.getElementById("height").value);
            var activity = Number(document.getElementById("activity").value);
            var res = document.getElementById("result");

            if (age == 0 || gender == "" || weight == 0 || height == 0 || activity == 0) {
                res.innerHTML = "Please fill all the fields properly!";
                return;
            }

            var heightInMeters = height / 100;
            var bmi = weight / (heightInMeters * heightInMeters);

            var bmr = 0;
            if (gender == "male") {
                bmr = (10 * weight) + (6.25 * height) - (5 * age) + 5;
            } else {
                bmr = (10 * weight) + (6.25 * height) - (5 * age) - 161;
            }

            var dailyCalories = bmr * activity;

            res.innerHTML = "<b>Your BMI:</b> " + bmi.toFixed(1) + "<br>" +
                            "<b>Daily Calories Needed:</b> " + dailyCalories.toFixed(0) + " kcal";
        }

        function register(event) {
            event.preventDefault();
            var firstName = document.getElementById("firstName").value;
            alert("Thank you " + firstName + "! Your gym registration is successful.");
            document.getElementById("myForm").reset();
        }
    </script>

</body>
</html>
