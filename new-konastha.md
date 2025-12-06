<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>New Konastha Computer Center</title>
    <link rel="stylesheet" href="styles.css">
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f9;
            color: #333;
        }

        header {
            background-color: #2a3d66;
            color: white;
            padding: 20px;
            text-align: center;
        }

        header h1 {
            margin: 0;
        }

        nav {
            display: flex;
            justify-content: center;
            background-color: #333;
        }

        nav a {
            color: white;
            padding: 14px 20px;
            text-decoration: none;
            text-align: center;
        }

        nav a:hover {
            background-color: #575757;
        }

        .container {
            width: 80%;
            margin: auto;
            overflow: hidden;
        }

        section {
            padding: 20px;
            margin: 20px 0;
            background-color: #ffffff;
            box-shadow: 0px 0px 10px rgba(0, 0, 0, 0.1);
        }

        .faculty, .course, .gallery {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
        }

        .faculty .faculty-member, .course .course-item {
            margin: 10px;
            padding: 15px;
            background-color: #f9f9f9;
            border-radius: 10px;
            box-shadow: 0px 0px 10px rgba(0, 0, 0, 0.1);
            width: 30%;
            text-align: center;
        }

        .faculty-member img, .course-item img {
            width: 100%;
            height: auto;
            border-radius: 10px;
        }

        .gallery img {
            width: 30%;
            height: auto;
            margin: 10px;
            border-radius: 10px;
            box-shadow: 0px 0px 10px rgba(0, 0, 0, 0.1);
        }

        .discounts {
            background-color: #f9f9f9;
            padding: 20px;
            border-radius: 10px;
            text-align: center;
        }

        .discounts h3 {
            color: #2a3d66;
        }

        .feedback-form textarea {
            width: 100%;
            padding: 10px;
            border-radius: 5px;
            border: 1px solid #ddd;
            resize: vertical;
        }

        footer {
            background-color: #2a3d66;
            color: white;
            text-align: center;
            padding: 10px;
            position: fixed;
            width: 100%;
            bottom: 0;
        }

        .map {
            width: 100%;
            height: 300px;
            background-color: #eee;
            margin-top: 20px;
        }
    </style>
</head>

<body>

    <header>
        <h1>New Konastha Computer Center</h1>
        <p>Your trusted computer solutions provider in Shahid Park, Freeganj, Ujjain</p>
    </header>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About Us</a>
        <a href="#faculty">Faculty</a>
        <a href="#courses">Courses</a>
        <a href="#gallery">Gallery</a>
        <a href="#feedback">Feedback</a>
        <a href="#contact">Contact</a>
    </nav>

    <div class="container">

        <!-- Home Section -->
        <section id="home">
            <h2>Welcome to New Konastha Computer Center</h2>
            <p>We offer quality computer education and services. Learn everything from basic computing to advanced software and hardware training.</p>
        </section>

        <!-- About Us Section -->
        <section id="about">
            <h2>About Us</h2>
            <p>Located at Shahid Park, Freeganj, Ujjain, New Konastha Computer Center provides a wide range of computer services and training programs. Our expert trainers focus on providing both practical and theoretical knowledge to help our students grow in the tech world.</p>
        </section>

        <!-- Faculty Section -->
        <section id="faculty">
            <h2>Meet Our Faculty</h2>
            <div class="faculty">
                <div class="faculty-member">
                    <img src="faculty1.jpg" alt="Faculty Member 1">
                    <h3>Mr.Rishi Verma</h3>
                    <p>Expert in Programming and Web Development</p>
                  
                    <p>Contact: +91-8085047708</p>
                </div>
                <div class="faculty-member">
                    <img src="faculty2.jpg" alt="Faculty Member 2">
                    <h3>Ms. Neha Sharma</h3>
                    <p>Specialized in Networking and Hardware</p>
                    <p>Contact: +91-9893856408</p>
                </div>
                <div class="faculty-member">
                    <img src="faculty3.jpg" alt="Faculty Member 3">
                    <h3>Mr.Chandrashekhar sen</h3>
                    <p>Software Development Expert</p>
                    <p>Contact: +91-6261018688</p>
                </div>
            </div>
        </section>

        <!-- Courses Section -->
        <section id="courses">
            <h2>Our Courses</h2>
            <div class="course">
                <div class="course-item">
                    <img src="course1.jpg" alt="Course 1">
                    <h3>Basic Computer Course</h3>
                    <p>Learn the fundamentals of computing. Perfect for beginners.</p>
                </div>
                <div class="course-item">
                    <img src="course2.jpg" alt="Course 2">
                    <h3>Web Development</h3>
                    <p>Master HTML, CSS, JavaScript, and more in this comprehensive course.</p>
                </div>
                <div class="course-item">
                    <img src="course3.jpg" alt="Course 3">
                    <h3>Networking Essentials</h3>
                    <p>Learn about networking basics, routers, and more!</p>
                </div>
            </div>
        </section>

        <!-- Discounts Section -->
        <section class="discounts">
            <h3>Special Discounts</h3>
            <p>Get 20% off on all courses for the first 10 enrollments this month!</p>
        </section>

        <!-- Student Feedback Section -->
        <section id="feedback">
            <h2>Student Feedback</h2>
            <form class="feedback-form">
                <label for="feedback">Your Feedback:</label><br>
                <textarea id="feedback" name="feedback" rows="4" placeholder="Please share your experience..."></textarea><br>
                <button type="submit">Submit Feedback</button>
            </form>
        </section>

        <!-- Photo Gallery Section -->
        <section id="gallery">
            <h2>Photo Gallery</h2>
            <div class="gallery">
                <img src="gallery1.jpg" alt="Gallery Image 1">
                <img src="gallery2.jpg" alt="Gallery Image 2">
                <img src="gallery3.jpg" alt="Gallery Image 3">
            </div>
        </section>

        <!-- Contact Section -->
        <section id="contact">
            <h2>Contact Us</h2>
            <p>Visit us at:</p>
            <p><strong>New Konastha Computer Center</strong><br>Shahid Park, Freeganj, Ujjain, Madhya Pradesh</p>
            <p>Email: <a href="mailto:newkonasthacomputer@gmsil.com">newkonasthacomputer.com</a></p>
            <p>Phone: +91-8085047708</p>
            
            <div class="map">
                <!-- Embed Google Maps Location -->
                <iframe src="https://www.google.com/maps/embed/v1/place?q=Shahid+Park,+Freeganj,+Ujjain&key=YOUR_GOOGLE_MAP_API_KEY" 
                        width="100%" height="100%" style="border:0;" allowfullscreen="" loading="lazy"></iframe>
            </div>
        </section>
