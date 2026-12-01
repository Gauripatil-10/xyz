# index.html


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: #0f172a;
            color: white;
            line-height: 1.6;
        }

        header {
            background: #1e293b;
            padding: 20px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        header h2 {
            color: #38bdf8;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 20px;
        }

        nav a:hover {
            color: #38bdf8;
        }

        section {
            padding: 70px 10%;
            text-align: center;
        }

        .home h1 {
            font-size: 45px;
            margin-bottom: 10px;
        }

        .home span {
            color: #38bdf8;
        }

        .home p {
            margin: 15px 0;
        }

        .btn {
            display: inline-block;
            background: #38bdf8;
            color: #0f172a;
            padding: 12px 25px;
            text-decoration: none;
            border-radius: 25px;
            margin-top: 15px;
            font-weight: bold;
        }

        h2 {
            color: #38bdf8;
            margin-bottom: 25px;
        }

        .skills, .projects {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
        }

        .card {
            background: #1e293b;
            padding: 25px;
            border-radius: 12px;
            width: 250px;
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-8px);
        }

        .card h3 {
            color: #38bdf8;
            margin-bottom: 10px;
        }

        #contact p {
            margin: 10px;
        }

        footer {
            background: #1e293b;
            text-align: center;
            padding: 20px;
            color: #cbd5e1;
        }

        @media(max-width: 600px) {
            header {
                flex-direction: column;
                gap: 15px;
            }

            nav a {
                margin: 5px;
                font-size: 14px;
            }

            .home h1 {
                font-size: 32px;
            }
        }
    </style>
</head>

<body>

    <header>
        <h2>MyPortfolio</h2>
        <nav>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#skills">Skills</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <section class="home" id="home">
        <h1>Hello, I'm <span>Your Name</span></h1>
        <h3>Web Developer</h3>
        <p>Welcome to my personal portfolio website.</p>
        <a href="#contact" class="btn">Contact Me</a>
    </section>

    <section id="about">
        <h2>About Me</h2>
        <p>
            I am a passionate web developer.
            I enjoy creating beautiful and responsive websites
            using HTML, CSS and JavaScript.
        </p>
    </section>

    <section id="skills">
        <h2>My Skills</h2>
        <div class="skills">
            <div class="card"><h3>HTML</h3><p>Web Structure</p></div>
            <div class="card"><h3>CSS</h3><p>Web Designing</p></div>
            <div class="card"><h3>JavaScript</h3><p>Web Development</p></div>
            <div class="card"><h3>Python</h3><p>Programming</p></div>
        </div>
    </section>

    <section id="projects">
        <h2>My Projects</h2>
        <div class="projects">
            <div class="card">
                <h3>Project 1</h3>
                <p>Personal Portfolio Website</p>
            </div>
            <div class="card">
                <h3>Project 2</h3>
                <p>Online Shopping Website</p>
            </div>
            <div class="card">
                <h3>Project 3</h3>
                <p>Student Management System</p>
            </div>
        </div>
    </section>

    <section id="contact">
        <h2>Contact Me</h2>
        <p>Email: yourname@gmail.com</p>
        <p>Phone: +91 1234567890</p>
        <p>Location: India</p>
    </section>

    <footer>
        <p>© 2026 Your Name | All Rights Reserved</p>
    </footer>

</body>
</html>

