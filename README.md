# King-Aifab
Graphics Portfolio website
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>[AKEREDOLU Inioluwa Faith] | Graphic Designer</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --navy: #000080;
      --royal: #4169E1;
      --gold: #FFD700;
      --white: #f9f9f9;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Poppins', sans-serif;
      background-color: var(--navy);
      color: var(--white);
      scroll-behavior: smooth;
    }

    header {
      background-color: var(--navy);
      padding: 1.5rem 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 1000;
    }

    header h1 {
      color: var(--gold);
      font-size: 1.5rem;
    }

    nav a {
      color: var(--white);
      margin-left: 1.5rem;
      text-decoration: none;
      font-weight: 500;
      transition: color 0.3s;
    }

    nav a:hover {
      color: var(--gold);
    }

    section {
      padding: 4rem 2rem;
      max-width: 1000px;
      margin: auto;
    }

    .hero {
      text-align: center;
      padding-top: 6rem;
      padding-bottom: 6rem;
    }

    .hero h2 {
      font-size: 2.5rem;
      color: var(--gold);
    }

    .hero p {
      margin: 1rem auto;
      font-size: 1.1rem;
      max-width: 600px;
    }

    .btn {
      display: inline-block;
      margin-top: 2rem;
      padding: 0.75rem 1.5rem;
      background-color: var(--gold);
      color: var(--navy);
      font-weight: bold;
      text-decoration: none;
      border-radius: 5px;
      transition: background 0.3s;
    }

    .btn:hover {
      background-color: var(--royal);
      color: var(--white);
    }

    .portfolio-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1.5rem;
      margin-top: 2rem;
    }

    .portfolio-item {
      background-color: #111851;
      padding: 1rem;
      border-radius: 8px;
    }

    .portfolio-item img {
      width: 100%;
      border-radius: 5px;
    }

    .services-list {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1.5rem;
      margin-top: 2rem;
    }

    .service {
      background-color: #111851;
      padding: 1rem;
      border-left: 5px solid var(--gold);
      border-radius: 6px;
    }

    footer {
      background-color: #000030;
      text-align: center;
      padding: 2rem;
      font-size: 0.9rem;
      color: #bbb;
    }

    a.social {
      margin: 0 0.5rem;
      color: var(--white);
    }

    @media (max-width: 600px) {
      nav {
        display: none;
      }
    }
  </style>
</head>
<body>

  <header>
    <h1>[Your Logo]</h1>
    <nav>
      <a href="#about">About</a>
      <a href="#portfolio">Portfolio</a>
      <a href="#services">Services</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section class="hero">
    <h2>Hi, I’m [Your Name]</h2>
    <p>I create compelling visual stories through Branding, Motion Graphics, Infographics, Logos, and Typography.</p>
    <a href="#portfolio" class="btn">View My Work</a>
  </section>

  <section id="about">
    <h2>About Me</h2>
    <p>
      I'm a graphic designer passionate about impactful visual communication. Whether it’s a bold brand identity, a dynamic motion graphic, or a clean infographic — I bring ideas to life with precision and style.
    </p>
  </section>

  <section id="portfolio">
    <h2>Portfolio</h2>
    <div class="portfolio-grid">
      <div class="portfolio-item">
        <img src="https://via.placeholder.com/400x250?text=Motion+Graphic+1" alt="Project 1" />
        <p><strong>Motion Graphic</strong> – Animated promo for a tech startup.</p>
      </div>
      <div class="portfolio-item">
        <img src="https://via.placeholder.com/400x250?text=Logo+Design" alt="Project 2" />
        <p><strong>Logo Design</strong> – Modern identity for a lifestyle brand.</p>
      </div>
      <div class="portfolio-item">
        <img src="https://via.placeholder.com/400x250?text=Infographic" alt="Project 3" />
        <p><strong>Infographic</strong> – Simplifying complex data for a finance client.</p>
      </div>
    </div>
  </section>

  <section id="services">
    <h2>Services</h2>
    <div class="services-list">
      <div class="service">
        <h3>Branding & Identity</h3>
        <p>Logo, brand guides, visual systems.</p>
      </div>
      <div class="service">
        <h3>Motion Graphics</h3>
        <p>Promo videos, explainers, social media animations.</p>
      </div>
      <div class="service">
        <h3>Infographics</h3>
        <p>Turning complex data into visual stories.</p>
      </div>
      <div class="service">
        <h3>Typography</h3>
        <p>Custom type treatments for print & digital.</p>
      </div>
    </div>
  </section>

  <section id="contact">
    <h2>Contact Me</h2>
    <p>Let's create something amazing. Reach me at:</p>
    <p>📧 hello@yourdomain.com</p>
    <p>
      <a href="#" class="social">Instagram</a> |
      <a href="#" class="social">Behance</a> |
      <a href="#" class="social">LinkedIn</a>
    </p>
  </section>

  <footer>
    &copy; 2025 [Your Name]. All rights reserved.
  </footer>

</body>
</html>
