<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Golla Kalyan Raju | Portfolio</title>

<style>
:root {
    --bg: #0f172a;
    --text: white;
    --card: rgba(255,255,255,0.05);
}

.light {
    --bg: #f4f4f4;
    --text: #111;
    --card: #ffffff;
}

body {
    margin: 0;
    font-family: 'Poppins', sans-serif;
    background: var(--bg);
    color: var(--text);
    transition: 0.3s;
}

/* Navbar */
nav {
    display: flex;
    justify-content: space-between;
    padding: 15px 50px;
    position: fixed;
    width: 100%;
    background: rgba(0,0,0,0.3);
    backdrop-filter: blur(10px);
}

nav a {
    color: var(--text);
    margin-left: 20px;
    text-decoration: none;
}

/* Toggle */
.toggle {
    cursor: pointer;
}

/* Hero */
.hero {
    height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
}
.hero img {
    width: 120px;
    border-radius: 50%;
    margin-bottom: 15px;
}
.hero h1 span {
    color: #38bdf8;
}

/* Button */
.btn {
    padding: 10px 20px;
    margin-top: 15px;
    background: #38bdf8;
    border: none;
    border-radius: 20px;
}

/* Sections */
section {
    padding: 80px 50px;
}

/* Cards */
.card {
    background: var(--card);
    padding: 20px;
    border-radius: 10px;
    margin: 10px 0;
}

/* Grid */
.projects {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(250px,1fr));
    gap: 20px;
}
</style>
</head>

<body>

<!-- Navbar -->
<nav>
    <div>Kalyan</div>
    <div>
        <a href="#about">About</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
        <span class="toggle" onclick="toggleMode()">🌙</span>
    </div>
</nav>

<!-- Hero -->
<div class="hero">
    <img src="profile.jpg" alt="profile">
    <h1>Hi, I'm <span>Kalyan</span></h1>
    <h3 id="typing"></h3>
    <a href="[kalyan.net resume-n.pdf](https://github.com/user-attachments/files/26290116/kalyan.net.resume-n.pdf)
" download>
        <button class="btn">Download Resume</button>
    </a>
</div>

<!-- About -->
<section id="about">
    <h2>About Me</h2>
    <div class="card">
        <p>
            I am a fresher passionate about Data Analytics and Development.
            Skilled in SQL, Excel, ASP.NET and Python.
        </p>
    </div>
</section>

<!-- Projects -->
<section id="projects">
    <h2>Projects</h2>
    <div class="projects">

        <div class="card">
            <h3>Gym Management</h3>
            <p>Manage gym operations and payments.</p>
            <a href="#">GitHub</a>
        </div>

        <div class="card">
            <h3>Leave System</h3>
            <p>Employee leave tracking system.</p>
            <a href="#">GitHub</a>
        </div>

        <div class="card">
            <h3>Skin Detection</h3>
            <p>AI-based disease detection.</p>
            <a href="#">GitHub</a>
        </div>

    </div>
</section>

<!-- Contact -->
<section id="contact">
    <h2>Contact</h2>
    <div class="card">
        <p>Email: gollakalyanraj44@gmail.com</p>
        <p>Phone: +91-9505976378</p>
    </div>
</section>

<script>
/* Typing Effect */
const text = ["Fullstack Web Developer", "Fresher"];
let i=0, j=0, current="", isDeleting=false;

function type() {
    current = text[i];
    
    if(isDeleting){
        document.getElementById("typing").innerHTML = current.substring(0,j--);
    } else {
        document.getElementById("typing").innerHTML = current.substring(0,j++);
    }

    if(!isDeleting && j===current.length){
        isDeleting=true;
        setTimeout(type,1000);
        return;
    }

    if(isDeleting && j===0){
        isDeleting=false;
        i=(i+1)%text.length;
    }

    setTimeout(type,100);
}
type();

/* Dark Mode */
function toggleMode(){
    document.body.classList.toggle("light");
}
</script>

</body>
</html>
