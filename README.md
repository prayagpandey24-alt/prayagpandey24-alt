<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Your Name | CS Student</title>
  <style>
    :root {
      --bg: #0d1117;
      --card: #161b22;
      --border: #30363d;
      --text: #c9d1d9;
      --heading: #f0f6fc;
      --accent: #58a6ff;
      --tag-bg: #1f6feb26;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      padding: 2rem 1rem;
    }

    .container {
      max-width: 760px;
      margin: 0 auto;
    }

    header {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 2rem;
      margin-bottom: 1.5rem;
    }

    h1 {
      color: var(--heading);
      font-size: 1.8rem;
      margin-bottom: 0.25rem;
    }

    .subtitle {
      color: var(--accent);
      font-weight: 500;
      margin-bottom: 1rem;
    }

    .links {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
      margin-top: 1.25rem;
    }

    .links a {
      text-decoration: none;
      color: var(--heading);
      background: #21262d;
      border: 1px solid var(--border);
      padding: 0.45rem 0.9rem;
      border-radius: 6px;
      font-size: 0.9rem;
      transition: border-color 0.2s;
    }

    .links a:hover {
      border-color: var(--accent);
    }

    section {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.5rem 2rem;
      margin-bottom: 1.5rem;
    }

    h2 {
      color: var(--heading);
      font-size: 1.2rem;
      margin-bottom: 1rem;
      border-bottom: 1px solid var(--border);
      padding-bottom: 0.5rem;
    }

    .skills {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .tag {
      background: var(--tag-bg);
      color: var(--accent);
      border: 1px solid #388bfd66;
      padding: 0.3rem 0.75rem;
      border-radius: 999px;
      font-size: 0.85rem;
    }

    .project {
      margin-bottom: 1.25rem;
    }

    .project:last-child {
      margin-bottom: 0;
    }

    .project h3 a {
      color: var(--accent);
      text-decoration: none;
      font-size: 1.05rem;
    }

    .project h3 a:hover {
      text-decoration: underline;
    }

    .project p {
      font-size: 0.95rem;
      margin-top: 0.25rem;
    }

    footer {
      text-align: center;
      font-size: 0.85rem;
      color: #8b949e;
      margin-top: 2rem;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Hi, I'm [Your Name] 👋</h1>
      <p class="subtitle">Computer Science Student | Aspiring Software Developer</p>
      <p>
        I'm passionate about algorithms, problem-solving, and building clean, efficient software. 
        Currently exploring data structures, web development, and system fundamentals.
      </p>
      <div class="links">
        <a href="https://github.com" target="_blank">GitHub</a>
        <a href="https://linkedin.com" target="_blank">LinkedIn</a>
        <a href="mailto:youremail@example.com">Email Me</a>
      </div>
    </header>

    <section>
      <h2>Skills & Technologies</h2>
      <div class="skills">
        <span class="tag">C</span>
        <span class="tag">C++</span>
        <span class="tag">Python</span>
        <span class="tag">HTML5</span>
        <span class="tag">CSS3</span>
        <span class="tag">JavaScript</span>
        <span class="tag">Git & GitHub</span>
        <span class="tag">Data Structures</span>
      </div>
    </section>

    <section>
      <h2>Featured Projects</h2>
      <div class="project">
        <h3><a href="https://github.com" target="_blank">Project One Title</a></h3>
        <p>A brief one-sentence description of what this project does and the language or tools you used.</p>
      </div>
      <div class="project">
        <h3><a href="https://github.com" target="_blank">Project Two Title</a></h3>
        <p>A brief one-sentence description highlighting a problem you solved or a concept you implemented.</p>
      </div>
    </section>

    <section>
      <h2>Education</h2>
      <p><strong>B.Tech / B.Sc. in Computer Science</strong> — Your University Name (2024 – 2028)</p>
    </section>

    <footer>
      <p>Built with HTML & CSS • Hosted on GitHub Pages</p>
    </footer>
  </div>
</body>
</html>

<!--
**prayagpandey24-alt/prayagpandey24-alt** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
