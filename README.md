# index.html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Moe´s TimeSafari - Time Travel Agency</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    html,body {
      height: 100%;
      margin: 0;
      font-family: 'Inter', 'Segoe UI', 'Roboto', Arial, sans-serif;
      background: linear-gradient(135deg, #09091a 40%, #455776 100%);
      color: #dbeafe;
      box-sizing: border-box;
    }
    body {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: start;
    }
    .glass {
      background: rgba(30,40,60,0.7);
      box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.37);
      border-radius: 30px;
      border: 1px solid rgba(255,255,255,0.18);
      transition: background 0.6s cubic-bezier(.4,0,.2,1);
    }
    header {
      width: 100%;
      text-align: center;
      padding: 2rem 0 1rem 0;
      font-size: 2.7rem;
      font-weight: bold;
      letter-spacing: 0.07em;
      background: linear-gradient(90deg, #00fbff 20%, #9979ff);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }
    nav {
      display: flex;
      justify-content: center;
      gap: 2rem;
      margin-bottom: 3rem;
    }
    nav a {
      padding: 0.5rem 1.5rem;
      background: linear-gradient(90deg, #223355 60%, #2b2853 100%);
      border-radius: 14px;
      color: #bee0ec;
      text-decoration: none;
      font-weight: 500;
      font-size: 1.05rem;
      opacity: 0.92;
      box-shadow: 0 2px 10px rgba(40,70,130,0.22);
      transition: background 0.5s, color 0.5s;
    }
    nav a:hover {
      background: linear-gradient(90deg, #00fbff 10%, #9979ff 100%);
      color: #313154;
      opacity: 1;
    }
    .hero {
      margin: 0 auto 4rem auto;
      padding: 3rem 2.5rem 2.5rem 2.5rem;
      max-width: 600px;
      text-align: center;
      position: relative;
      background: linear-gradient(160deg, rgba(60,60,100,0.65) 25%, rgba(10,30,50,0.7) 100%);
      border-radius: 22px;
      box-shadow: 0 4px 30px rgba(32,32,94,0.13);
    }
    .aurora-gradient {
      position: absolute;
      top: -90px;
      left: -80px;
      width: 220px;
      height: 180px;
      z-index: -1;
      border-radius: 50%;
      background: radial-gradient(circle at 60% 40%, #a576ff 0%, #00fbff 55%, transparent 100%);
      filter: blur(56px);
      opacity: 0.5;
      animation: aurora 6s linear infinite alternate;
    }
    @keyframes aurora {
      0%   {transform: scale(1) translateY(0);}
      50%  {transform: scale(1.06) translateY(10px);}
      100% {transform: scale(1.14) translateY(-15px);}
    }
    h1 {
      font-size: 2.3rem;
      letter-spacing: 0.05em;
      margin-bottom: 1rem;
      color: #bee0ec;
      font-family: 'Orbitron', 'Inter', 'Segoe UI', sans-serif;
    }
    .subtitle {
      font-size: 1.17rem;
      color: #ccaaff;
      margin-bottom: 2rem;
      opacity: 0.8;
    }
    .glass-card {
      max-width: 380px;
      margin: 1.5rem auto;
      padding: 1.5rem 2rem;
      border-radius: 18px;
      background: rgba(80,90,130,0.20);
      box-shadow: 0 3px 24px rgba(95,130,230,0.11);
      transition: box-shadow 0.4s cubic-bezier(.4,0,.2,1);
    }
    .glass-card h2 {
      color: #00fbff;
      font-size: 1.28rem;
      margin-bottom: 0.5rem;
    }
    .glass-card p {
      font-size: 1rem;
      color: #cfeafc;
      line-height: 1.5;
      opacity: 0.95;
    }
    .booking-btn {
      margin: 1.0rem auto 0 auto;
      display: inline-block;
      font-size: 1.08rem;
      padding: 0.8rem 2rem;
      border-radius: 18px;
      background: linear-gradient(90deg, #00fbff 20%, #9979ff 100%);
      color: #232248;
      font-weight: 600;
      border: none;
      box-shadow: 0 2px 12px rgba(0,251,255,0.13);
      cursor: pointer;
      transition: background 0.6s, color 0.3s, box-shadow 0.3s;
      letter-spacing: 0.04em;
    }
    .booking-btn:hover {
      background: linear-gradient(90deg, #9979ff 20%, #00fbff 100%);
      color: #ffffff;
      box-shadow: 0 6px 20px rgba(80,100,230,0.15);
    }
    footer {
      margin-top: 5rem;
      text-align: center;
      color: #8574b3;
      font-size: 0.95rem;
      opacity: 0.35;
      padding-bottom: 2rem;
      letter-spacing: 0.03em;
    }
    @media (max-width: 500px) {
      .hero, .glass-card {padding: 1rem;}
      header {font-size: 1.6rem;}
      nav {gap:0.7rem;}
    }
  </style>
</head>
<body>
  <header>Moe´s TimeSafari</header>
  <nav>
    <a href="#">Book Trip</a>
    <a href="#">Destinations</a>
    <a href="#">Pricing</a>
    <a href="#">Future+Past</a>
    <a href="#">FAQ</a>
  </nav>
  <section class="hero glass">
    <div class="aurora-gradient"></div>
    <h1>Time travel. For everyone.</h1>
    <div class="subtitle">
      Instantly visit the past or future. Explore epochs—yesterday, tomorrow, or centuries beyond.<br>
      <span style="color:#79fff1;">Inspired by Black Mirror's techno-minimalism.</span>
    </div>
    <button class="booking-btn">Book Your Journey</button>
  </section>
  <div class="glass-card glass">
    <h2>Why travel through time?</h2>
    <p>
      Relive legendary history, fix past mistakes, or leap ahead to the dawn of a new era.<br>
      Every moment is yours to explore—safe, seamless, and guided by our advanced AI companions.
    </p>
  </div>
  <div class="glass-card glass">
    <h2>Smooth Futures</h2>
    <p>
      Our technology makes every transition effortless. No hard edges. Just floating into a new reality.<br>
      Soft gradients, elegant glass surfaces, and a seamless user journey—like stepping through a Black Mirror portal.
    </p>
  </div>
  <footer>
    Moe´s TimeSafari © 2025 &mdash; Agency for Temporal Exploration
  </footer>
</body>
</html>
