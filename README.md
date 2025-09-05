# Index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sachin | Resume</title>
  <style>
    /* Basic reset */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: Arial, sans-serif;
      line-height: 1.6;
      background: #f4f4f9;
      color: #333;
    }

    .container {
      max-width: 900px;
      margin: 20px auto;
      background: #fff;
      padding: 30px;
      border-radius: 10px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }

    header {
      text-align: center;
      margin-bottom: 20px;
    }

    header h1 {
      font-size: 2rem;
      color: #222;
    }

    header p {
      font-size: 1rem;
      color: #555;
    }

    section {
      margin-bottom: 25px;
    }

    section h2 {
      font-size: 1.5rem;
      border-bottom: 2px solid #333;
      margin-bottom: 10px;
      padding-bottom: 5px;
    }

    ul {
      list-style: none;
      padding-left: 0;
    }

    ul li {
      margin: 8px 0;
    }

    .skills span {
      display: inline-block;
      background: #e3e3ff;
      color: #333;
      padding: 5px 10px;
      border-radius: 5px;
      margin: 5px 5px 0 0;
    }

    footer {
      text-align: center;
      margin-top: 20px;
      font-size: 0.9rem;
      color: #555;
    }

    /* Button style */
    .btn {
      display: inline-block;
      padding: 10px 15px;
      margin-top: 10px;
      background: #333;
      color: #fff;
      border-radius: 5px;
      text-decoration: none;
      transition: background 0.3s;
    }

    .btn:hover {
      background: #555;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Sachin Madhavan</h1>
      <p>Email: sachin@email.com | Phone: +91 98765 43210</p>
      <p>Location: India | GitHub: github.com/sachin | Portfolio: sachin.dev</p>
    </header>

    <section>
      <h2>About Me</h2>
      <p>A passionate web developer skilled in creating responsive, modern websites using HTML, CSS, and JavaScript. Interested in building user-friendly applications and learning new technologies.</p>
    </section>

    <section>
      <h2>Education</h2>
      <ul>
        <li><strong>Bachelor of Computer Science</strong> – XYZ University (2020–2023)</li>
        <li><strong>Higher Secondary</strong> – ABC School (2018–2020)</li>
      </ul>
    </section>

    <section>
      <h2>Skills</h2>
      <div class="skills">
        <span>HTML5</span>
        <span>CSS3</span>
        <span>JavaScript</span>
        <span>React</span>
        <span>Git & GitHub</span>
      </div>
    </section>

    <section>
      <h2>Projects</h2>
      <ul>
        <li><strong>Portfolio Website</strong> – A personal portfolio showcasing my projects and skills.</li>
        <li><strong>Todo App</strong> – A simple task manager built with JavaScript.</li>
        <li><strong>Responsive Resume</strong> – This resume webpage itself!</li>
      </ul>
    </section>

    <section>
      <h2>Experience</h2>
      <ul>
        <li><strong>Web Developer Intern</strong> – Tech Solutions Pvt Ltd (June 2022 – Dec 2022)</li>
        <p>Worked on responsive front-end design, bug fixing, and team collaboration.</p>
      </ul>
    </section>

    <footer>
      <p>© 2025 Sachin Madhavan | Designed with ❤️</p>
      <a href="#" class="btn" onclick="downloadResume()">Download Resume (PDF)</a>
    </footer>
  </div>

  <script>
    function downloadResume() {
      alert("Resume download feature coming soon!");
    }
  </script>
</body>
</html>
