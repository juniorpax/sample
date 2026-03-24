# sample<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PrimeSelect</title>

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Inter', sans-serif;
}

body {
  background: #000;
  color: #fff;
}

/* NAVBAR */
nav {
  display: flex;
  justify-content: space-between;
  padding: 20px 60px;
  position: fixed;
  width: 100%;
  background: rgba(0,0,0,0.8);
  backdrop-filter: blur(10px);
}

nav h1 {
  color: gold;
}

nav button {
  padding: 10px 20px;
  background: gold;
  border: none;
  cursor: pointer;
}

/* HERO */
.hero {
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 0 60px;
}

.hero h1 {
  font-size: 3rem;
  max-width: 600px;
}

.hero p {
  margin: 20px 0;
  color: #ccc;
}

.hero button {
  padding: 15px 30px;
  background: gold;
  border: none;
  cursor: pointer;
}

/* SECTION */
section {
  padding: 100px 60px;
}

/* CARDS */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px,1fr));
  gap: 20px;
}

.card {
  background: #111;
  padding: 20px;
  border: 1px solid #222;
  transition: 0.3s;
}

.card:hover {
  transform: translateY(-10px);
  border-color: gold;
}

/* CTA */
.cta {
  text-align: center;
}

.cta h2 {
  font-size: 2rem;
  margin-bottom: 20px;
}

.cta button {
  padding: 15px 30px;
  background: gold;
  border: none;
}

/* ANIMATION */
.fade {
  opacity: 0;
  transform: translateY(40px);
  transition: all 1s ease;
}

.fade.show {
  opacity: 1;
  transform: translateY(0);
}
</style>
</head>

<body>

<nav>
  <h1>PrimeSelect</h1>
  <button>Explore</button>
</nav>

<!-- HERO -->
<div class="hero">
  <h1>Stop Searching. Start Choosing the Best.</h1>
  <p>Only top-tier freelancers. Already selected.</p>
  <button>Explore Top Services</button>
</div>

<!-- HOW IT WORKS -->
<section class="fade">
  <h2>How It Works</h2>
  <div class="grid">
    <div class="card">
      <h3>We Select</h3>
      <p>Only the best experts are approved.</p>
    </div>
    <div class="card">
      <h3>You Choose</h3>
      <p>Browse curated top-tier services.</p>
    </div>
    <div class="card">
      <h3>Get Results</h3>
      <p>Work with confidence and win.</p>
    </div>
  </div>
</section>

<!-- CATEGORIES -->
<section class="fade">
  <h2>Categories</h2>
  <div class="grid">
    <div class="card">Web Design</div>
    <div class="card">Video Editing</div>
    <div class="card">Copywriting</div>
    <div class="card">Marketing</div>
  </div>
</section>

<!-- FEATURED -->
<section class="fade">
  <h2>Top Web Designers</h2>
  <div class="grid">
    <div class="card">
      <h3>Sophia</h3>
      <p>⭐ 4.9 — WordPress Expert</p>
      <button>View</button>
    </div>
    <div class="card">
      <h3>Alex</h3>
      <p>⭐ 4.8 — UI Designer</p>
      <button>View</button>
    </div>
  </div>
</section>

<!-- CTA -->
<section class="cta fade">
  <h2>Only the Best. Already Selected.</h2>
  <button>Find Your Expert</button>
</section>

<script>
const faders = document.querySelectorAll('.fade');

window.addEventListener('scroll', () => {
  faders.forEach(el => {
    const rect = el.getBoundingClientRect().top;
    if (rect < window.innerHeight - 100) {
      el.classList.add('show');
    }
  });
});
</script>

</body>
</html>
