<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Portfolio</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f4f4f4;
    color: #333;
}

/* Navbar */
nav {
    background: #222;
    color: white;
    padding: 10px;
    display: flex;
    justify-content: space-between;
}

nav a {
    color: white;
    margin: 0 10px;
    text-decoration: none;
}

/* Sections */
section {
    padding: 40px;
}

/* Home */
#home {
    text-align: center;
    background: #007bff;
    color: white;
}

#home img {
    width: 120px;
    border-radius: 50%;
}

/* Cards */
.card {
    background: white;
    padding: 15px;
    margin: 10px 0;
    border-radius: 8px;
}

/* Gallery */
.gallery img {
    width: 150px;
    margin: 5px;
    border-radius: 5px;
}

/* Dark Mode */
.dark {
    background: #121212;
    color: white;
}

.dark nav {
    background: black;
}
</style>
</head>

<body>

<nav>
    <div>My Portfolio</div>
    <div>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#achievements">Achievements</a>
        <a href="#projects">Projects</a>
        <a href="#gallery">Gallery</a>
        <a href="#contact">Contact</a>
        <button onclick="toggleDark()">🌙</button>
    </div>
</nav>

<section id="home">
    <img src="assets/profile.jpg" alt="Profile">
    <h1>Your Name</h1>
    <p>Short introduction about yourself</p>
</section>

<section id="about">
    <h2>About Me</h2>
    <p>Education, interests, goals, strengths</p>
</section>

<section id="achievements">
    <h2>Achievements</h2>

    <div class="card">
        <h3>AI4A Project</h3>
        <p>Description</p>
    </div>

    <div class="card">
        <h3>Design Thinking Project</h3>
        <p>Description</p>
    </div>

    <div class="card">
        <h3>ACE Project</h3>
        <p>Description</p>
    </div>

    <div class="card">
        <h3>Certificates</h3>
        <p>Coursera, NetAcad, Yuva AI</p>
    </div>
</section>

<section id="projects">
    <h2>Projects</h2>

    <div class="card">
        <h3>Project 1</h3>
        <p>Description + link</p>
    </div>

</section>

<section id="gallery">
    <h2>Gallery</h2>
    <div class="gallery">
        <img src="assets/img1.jpg">
        <img src="assets/img2.jpg">
    </div>
</section>

<section id="contact">
    <h2>Contact</h2>
    <p>Email: your@email.com</p>
    <p>Phone: 1234567890</p>
    <p>GitHub: yourlink</p>
    <p>LinkedIn: yourlink</p>
</section>

<script>
function toggleDark() {
    document.body.classList.toggle("dark");
}
</script>

</body>
</html>
