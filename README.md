<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Portfolio website of Sagar C Nambiar — aspiring developer and coding enthusiast.">
  <title>Sagar C Nambiar | Portfolio</title>
  <style>
    :root {
      --bg: #0b1020; --panel: #121a2e; --text: #f4f7ff;
      --muted: #aab5cc; --accent: #72e0c1; --accent2: #8ea7ff;
      --line: rgba(255,255,255,.11);
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, Segoe UI, sans-serif;
      color: var(--text); background:
        radial-gradient(circle at 80% 10%, rgba(114,224,193,.12), transparent 28rem),
        radial-gradient(circle at 5% 45%, rgba(142,167,255,.12), transparent 30rem), var(--bg);
      line-height: 1.6;
    }
    a { color: inherit; text-decoration: none; }
    .wrap { width: min(1080px, 90%); margin: auto; }
    header { position: sticky; top: 0; z-index: 5; backdrop-filter: blur(16px); background: rgba(11,16,32,.78); border-bottom: 1px solid var(--line); }
    nav { min-height: 72px; display: flex; align-items: center; justify-content: space-between; gap: 20px; }
    .logo { font-weight: 800; letter-spacing: .04em; }
    .logo span { color: var(--accent); }
    .navlinks { display: flex; gap: 25px; color: var(--muted); font-size: .94rem; }
    .navlinks a:hover { color: var(--accent); }
    .hero { min-height: 78vh; display: grid; align-items: center; padding: 82px 0 70px; }
    .eyebrow { color: var(--accent); text-transform: uppercase; letter-spacing: .18em; font-size: .78rem; font-weight: 700; }
    h1 { font-size: clamp(2.7rem, 7vw, 5.5rem); line-height: 1.04; letter-spacing: -.055em; margin: 18px 0; }
    h1 span { color: var(--accent); }
    .intro { max-width: 650px; color: var(--muted); font-size: clamp(1rem, 2vw, 1.18rem); }
    .actions { display: flex; flex-wrap: wrap; gap: 13px; margin-top: 30px; }
    .btn { display: inline-flex; align-items: center; justify-content: center; padding: 12px 20px; border-radius: 999px; font-weight: 700; border: 1px solid var(--line); transition: .2s; }
    .btn.primary { background: var(--accent); color: #08131b; border-color: var(--accent); }
    .btn:hover { transform: translateY(-3px); }
    section { padding: 76px 0; }
    .section-title { font-size: clamp(1.8rem, 4vw, 2.6rem); letter-spacing: -.035em; margin-bottom: 12px; }
    .section-lead { color: var(--muted); max-width: 650px; margin-bottom: 30px; }
    .grid { display: grid; grid-template-columns: repeat(2, minmax(0,1fr)); gap: 18px; }
    .card { background: linear-gradient(145deg, rgba(255,255,255,.055), rgba(255,255,255,.025)); border: 1px solid var(--line); border-radius: 20px; padding: 25px; }
    .card h3 { margin-bottom: 8px; font-size: 1.15rem; }
    .card p { color: var(--muted); }
    .chips { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 18px; }
    .chip { border: 1px solid rgba(114,224,193,.28); color: var(--accent); background: rgba(114,224,193,.07); padding: 7px 12px; border-radius: 999px; font-size: .9rem; }
    .profile { display: grid; grid-template-columns: 1.2fr .8fr; gap: 20px; align-items: stretch; }
    .fact { padding: 18px 0; border-bottom: 1px solid var(--line); display: flex; justify-content: space-between; gap: 20px; }
    .fact:last-child { border: 0; }
    .fact span:first-child { color: var(--muted); }
    .fact strong { text-align: right; }
    .contact-card { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 20px; }
    footer { border-top: 1px solid var(--line); color: var(--muted); padding: 25px 0; font-size: .9rem; }
    @media (max-width: 700px) {
      .navlinks { gap: 13px; font-size: .82rem; }
      .grid, .profile { grid-template-columns: 1fr; }
      .hero { min-height: 70vh; }
    }
    @media (max-width: 430px) {
      nav { align-items: flex-start; flex-direction: column; padding: 15px 0; }
      .navlinks { width: 100%; justify-content: space-between; }
    }
  </style>
</head>
<body>
  <header>
    <nav class="wrap">
      <a class="logo" href="#home">SAGAR<span>.</span></a>
      <div class="navlinks">
        <a href="#about">About</a><a href="#skills">Skills</a><a href="#contact">Contact</a>
      </div>
    </nav>
  </header>

  <main>
    <section class="hero wrap" id="home">
      <div>
        <p class="eyebrow">Developer • Learner • Creator</p>
        <h1>Hi, I'm<br><span>Sagar C Nambiar.</span></h1>
        <p class="intro">I'm a coding enthusiast who enjoys learning programming languages, exploring technology, and turning ideas into useful digital experiences.</p>
        <div class="actions">
          <a class="btn primary" href="#contact">Get in touch</a>
          <a class="btn" href="#about">Explore my portfolio</a>
        </div>
      </div>
    </section>

    <section id="about">
      <div class="wrap">
        <p class="eyebrow">A little about me</p>
        <h2 class="section-title">Curious mind. Creative code.</h2>
        <p class="section-lead">I enjoy building my knowledge through coding and practical projects. I'm always interested in discovering new tools, improving my skills, and learning how technology can solve everyday problems.</p>
        <div class="profile">
          <div class="card">
            <h3>My approach</h3>
            <p>Learn continuously, practise consistently, and keep improving one project at a time. I enjoy exploring different coding languages and expanding my development skills.</p>
          </div>
          <div class="card">
            <h3>Profile details</h3>
            <div class="fact"><span>Name</span><strong>Sagar C Nambiar</strong></div>
            <div class="fact"><span>Age</span><strong>23</strong></div>
            <div class="fact"><span>Instagram</span><strong>__sagar_c__</strong></div>
            <div class="fact"><span>Interest</span><strong>Programming & technology</strong></div>
          </div>
        </div>
      </div>
    </section>

    <section id="skills">
      <div class="wrap">
        <p class="eyebrow">What I enjoy</p>
        <h2 class="section-title">Coding & skills</h2>
        <p class="section-lead">I know and explore multiple coding languages. I'm continuing to strengthen my programming, problem-solving, and web development abilities.</p>
        <div class="card">
          <h3>Areas of interest</h3>
          <div class="chips">
            <span class="chip">Programming</span>
            <span class="chip">Web Development</span>
            <span class="chip">Problem Solving</span>
            <span class="chip">Learning New Languages</span>
            <span class="chip">Technology</span>
          </div>
          <p style="margin-top:18px;font-size:.92rem">Add your exact programming languages here to make this section more personal.</p>
        </div>
      </div>
    </section>

    <section id="contact">
      <div class="wrap">
        <div class="card contact-card">
          <div>
            <p class="eyebrow">Let's connect</p>
            <h2 class="section-title" style="margin:7px 0">Have an idea? Let's talk.</h2>
            <p class="section-lead" style="margin:0">Follow me on Instagram and say hello.</p>
          </div>
          <a class="btn primary" href="https://www.instagram.com/__sagar_c__/" target="_blank" rel="noopener noreferrer">Instagram ↗</a>
        </div>
      </div>
    </section>
  </main>

  <footer><div class="wrap">© <span id="year"></span> Sagar C Nambiar. Built with curiosity and code.</div></footer>
  <script>document.getElementById('year').textContent = new Date().getFullYear();</script>
</body>
</html>
