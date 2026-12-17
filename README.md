[style.css](https://github.com/user-attachments/files/36508119/style.css)
[index.html](https://github.com/user-attachments/files/36508129/index.html)<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Digital Portfolio</title>
    <link rel="stylesheet" href="style.css">
    </head>
    <body>

<!--NAVIGATION BAR-->
<nav class="navbar">
    <a class="logo" href="#home">MY PORTFOLIO</a>
    <div class="nav-links">
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="projects">Projects</a>
        <a href="#contact">Contact</a>
    </div>
</nav>

<!--HEADER AND PROFILE PICTURE-->
<header class="hero" id="home">
    <div class="hero-text">
        <h1>Hi, I'm Grace!</h1>
        <h2>I Build Cool Things.</h2>
        <p>Student | Creator | Future Developer</p>
        <a class="button" href="#projects">My Projects</a>
    </div>
    <img class="profile-photo" src="images/Dreamy Lavender Arts Emblem.png" alt="My Profile Picture">
</header>

<!--ABOUT ME SECTION-->
<section class="section about" id="about">
    <h2>About Me</h2>
    <p>I am a student who enjoys coding, solving problems, and creating websites.</p>
    <div class="skills">
        <span>HTML</span>
        <span>CSS</span>
        <span>JavaScript</span>
    </div>
</section>

<!--MY PROJECTS SECTION-->
<section class="section" id="projects">
<h2>My Projects</h2>
<p>CHeck out some of my projects!</p>
    <div class="projects-grid">
        <div class="project-card">
        <img class="project-image" scr="images/project1.jpg" alt="Project 1">
        <div class="project-body">
            <h3>Project One</h3>
            <p>My first website project.</p>
            <a href="#">View Project</a>
        </div>
    </div>
    <div class="project-card">
        <img class="project-image" scr="images/project2.jpg" alt="Project 2">   
        <div class="project-body">
            <h3>Project Two</h3>
            <p>My second website project.</p>
            <a href="#">View Project</a>
        </div>
    <div>
        <div class="project-card">
            <img class="project-image" scr="images/project3.jpg" alt="Project 3">
            <div class="project-body">
                <h3>Project Three</h3>
                <p>My third website project.</p>
                <a href="#">View Project</a>
            </div>
        </div>
    </div>
</section>

<!--CONTACT SECTION-->
<section class="section contact" id="contact">
    <h2>Contact Me</h2>
    <p>Want to learn more about my work?</p>
    <a class="button" href="mailto:gzheng32@keswickchristian.org">Email Me</a>
</section>
<!--FOOTER-->
<footer>
    <p>My Digital Portfolio | Made with HTML, CSS, and JavaScript</p>
</footer>



         </body>
    </html>
    
