<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Placement Management Portal</title>
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <nav>
            <div class="logo">Placement Portal</div>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="contact.html">Contact</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section id="home" class="hero">
            <div class="hero-content">
                <h1>Empowering Careers, Connecting Talents</h1>
                <p>Your gateway to professional success starts here.</p>
                <div class="hero-stats">
                    <div class="stat">
                        <h3 class="counter" data-target="5000">0</h3>
                        <p>Students</p>
                    </div>
                    <div class="stat">
                        <h3 class="counter" data-target="150">0</h3>
                        <p>Companies</p>
                    </div>
                    <div class="stat">
                        <h3 class="counter percent" data-target="95">0</h3>
                        <p>Placement Rate</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="services" class="login-options-section">
            <div class="center-content">
                <h2>Login Portal</h2>
                <div class="login-cards">
                    <div class="login-card student">
                        <div class="login-icon">🎓</div>
                        <h3>Student Login</h3>
                        <p>Access your placement dashboard</p>
                        <button onclick="window.location.href='student-login.html'">Login</button>
                    </div>
                    <div class="login-card placement-coord">
                        <div class="login-icon">👔</div>
                        <h3>Placement Coordinator Login</h3>
                        <p>Manage placement activities</p>
                        <button onclick="window.location.href='coordinator-login.html'">Login</button>
                    </div>
                    <div class="login-card student-coord">
                        <div class="login-icon">📚</div>
                        <h3>Student Coordinator Login</h3>
                        <p>Assist students with placement activities</p>
                        <button onclick="window.location.href='student-coordinator-login.html'">Login</button>
                    </div>
                </div>
            </div>
        </section>

        <section id="about" class="about-section">
            <div class="center-content">
                <h2>About Us</h2>
                <div class="about-content">
                    <div class="about-card">
                        <h3>Our Mission</h3>
                        <p>
                            Our mission is to bridge the gap between students and the corporate world by providing a seamless, 
                            efficient, and technology-driven placement platform. We aim to empower students with career 
                            opportunities that align with their skills and aspirations while assisting companies in recruiting 
                            top talent from our institution.
                        </p>
                    </div>
                    <div class="about-card">
                        <h3>Our Vision</h3>
                        <p>
                            To be the most trusted and advanced placement management system, fostering career success 
                            for students through strong industry collaborations, innovative career guidance, and a commitment 
                            to excellence in employment facilitation. We envision a future where every student finds their ideal 
                            career path effortlessly.
                        </p>
                    </div><div class="about-card">
                        <h3>Core Values</h3>
                        <ul class="core-values">
                            <li>Upholding transparency and ethical practices in all interactions.</li>
                            <li>Embracing new technologies and approaches to enhance placement efficiency.</li>
                            <li>Ensuring equal opportunities for all, regardless of background or field of study.</li>
                            <li>Striving to provide high-quality placement services and career support.</li>
                            <li>Fostering strong partnerships between students, institutions, and recruiters.</li>
                        </ul>
                    </div>
                    
                </div>
            </div>
        </section>
    </main>

    <footer>
        <p>&copy; 2025 Placement Portal. All Rights Reserved.</p>
        <div class="social-links">
            <a href="#">Facebook</a>
            <a href="#">Twitter</a>
            <a href="#">LinkedIn</a>
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>
