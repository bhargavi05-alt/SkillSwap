# SkillSwap
SkillSwap is a web-based platform that allows users to teach their skills and learn new ones through mutual exchange. It promotes peer-to-peer learning, collaboration, and skill development, making education accessible, interactive, and affordable for everyone.

HTML CODE:-
<!DOCTYPE html>
<html>
<head>
<title>SkillSwap</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css"
rel="stylesheet">
<style>
body {
background-color: #f5f7fb;
}
section {
padding: 30px 0;
}
.hero {
background-color: #eaf0ff;
padding: 40px;
text-align: center;
}
footer {
background-color: #172554;
color: white;
text-align: center;
padding: 15px;
}
</style>
</head>
<body>
<!-- Navbar -->
<nav class="navbar navbar-expand-lg bg-white">
<div class="container">
<a class="navbar-brand" href="#home">SkillSwap</a>
<div class="navbar-nav ms-auto">
<a class="nav-link" href="#home">Home</a>
<a class="nav-link" href="#login">Login</a>
<a class="nav-link" href="#dashboard">Dashboard</a>
<a class="nav-link" href="#explore">Explore</a>
<a class="nav-link" href="#request">Request</a>
<a class="nav-link" href="#profile">Profile</a>
<a class="nav-link" href="#messages">Messages</a>
<a class="nav-link" href="#learning">Learning</a>
</div>
</div>
</nav>
<div class="container">
<!-- Home -->
<section id="home">
<div class="hero">
<h1>Welcome to SkillSwap!</h1>
<h4>Learn Something. Teach Something.</h4>
<p>Exchange skills with other students.</p>
<a href="#explore" class="btn btn-primary">Explore Skills</a>
</div>
<h2 class="text-center mt-4">About SkillSwap</h2>
<p class="text-center">A platform where students teach and learn new skills from each
other.</p>
</section>
<!-- Login -->
<section id="login">
<div class="card p-4 mx-auto" style="max-width:500px">
<h2 class="text-center">Login / Sign Up</h2>
<form>
<input type="text" class="form-control mb-3" placeholder="Enter Name">
<input type="email" class="form-control mb-3" placeholder="Enter Email">
<input type="password" class="form-control mb-3" placeholder="Enter Password">
<button class="btn btn-primary w-100">Login</button>
</form>
</div>
</section>
<!-- Dashboard -->
<section id="dashboard">
<h2 class="text-center">My Dashboard</h2>
<div class="row mt-3">
<div class="col-md-4">
<div class="card p-3 mb-3">
<h5>Skills I Can Teach</h5>
<p>HTML, C, PowerPoint</p>
</div>
</div>
<div class="col-md-4">
<div class="card p-3 mb-3">
<h5>Skills I Want to Learn</h5>
<p>Python, Designing, Editing</p>
</div>
</div>
<div class="col-md-4">
<div class="card p-3 mb-3">
<h5>Connections</h5>
<p>5 Students Connected</p>
</div>
</div>
</div>
</section>
<!-- Explore -->
<section id="explore">
<h2>Explore Skills</h2>
<p>Find students and exchange skills.</p>
<div class="row">
<div class="col-md-4">
<div class="card p-3 mb-3">
<h5>Aarav Sharma</h5>
<p>Teaches: HTML, CSS</p>
<p>Wants: Python</p>
<a href="#request" class="btn btn-primary">Send Request</a>
</div>
</div>
<div class="col-md-4">
<div class="card p-3 mb-3">
<h5>Priya Verma</h5>
<p>Teaches: Photoshop, Canva</p>
<p>Wants: Web Development</p>
<a href="#request" class="btn btn-primary">Send Request</a>
</div>
</div>
<div class="col-md-4">
<div class="card p-3 mb-3">
<h5>Rahul Patil</h5>
<p>Teaches: C Programming</p>
<p>Wants: Video Editing</p>
<a href="#request" class="btn btn-primary">Send Request</a>
</div>
</div>
</div>
</section>
<!-- Request -->
<section id="request">
<div class="card p-4 mx-auto" style="max-width:500px">
<h2 class="text-center">Skill Exchange Request</h2>
<form>
<label>Student Name</label>
<input type="text" class="form-control mb-3" value="Aarav Sharma" readonly>
<label>Skill to Learn</label>
<select class="form-select mb-3">
<option>Python</option>
<option>Graphic Designing</option>
<option>Video Editing</option>
</select>
<label>Skill to Teach</label>
<select class="form-select mb-3">
<option>HTML</option>
<option>C Programming</option>
<option>PowerPoint</option>
</select>
<label>Mode</label>
<select class="form-select mb-3">
<option>Online</option>
<option>Offline</option>
</select>
<textarea class="form-control mb-3" placeholder="Write Message"></textarea>
<button class="btn btn-primary w-100">Send Request</button>
</form>
</div>
</section>
<!-- Profile -->
<section id="profile">
<div class="card p-4 text-center mx-auto" style="max-width:500px">
<h2>Aarav Sharma</h2>
<p>B.Tech Computer Science Student</p>
<p>College: ABC Engineering College</p>
<h5>Skills</h5>
<p>Python, Designing, Video Editing</p>
<h5>About Me</h5>
<p>I love learning and teaching new skills.</p>
<a href="#request" class="btn btn-primary">Send Request</a>
</div>
</section>
<!-- Messages -->
<section id="messages">
<div class="card p-4">
<h2>Messages</h2>
<p><b>Aarav:</b> Hi! I can teach Python.</p>
<p><b>You:</b> I can teach HTML.</p>
<p><b>Aarav:</b> Let's exchange skills!</p>
<form>
</form>
</div>
</section>
<input type="text" class="form-control mb-2" placeholder="Type Message">
<button class="btn btn-primary">Send</button>
<!-- Learning -->
<section id="learning">
<h2>My Learning Progress</h2>
<div class="card p-3 mb-3">
<h5>Python - 60%</h5>
<div class="progress">
<div class="progress-bar" style="width:60%">60%</div>
</div>
</div>
<div class="card p-3 mb-3">
<h5>Graphic Designing - 30%</h5>
<div class="progress">
<div class="progress-bar" style="width:30%">30%</div>
</div>
</div>
<div class="card p-3">
<h5>Skills I Have Taught</h5>
<p>HTML, C Programming, PowerPoint</p>
<p>Completed Exchanges: HTML Learning</p>
</div>
</section>
</div>
<!-- Footer -->
<footer>
</footer>
© 2026 SkillSwap | Learn Together, Grow Together

</body>
</html>

FIGMA LINK:-https://www.figma.com/design/
NPgaIuuGMZo0VYaNKZ7kZR/CWS-LA2?node-
id=0-1&t=0N1D9K1gNmf58rv5-1
