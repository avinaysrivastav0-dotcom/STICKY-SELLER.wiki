Welcome to the STICKY-SELLER wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>STICKY SELLER</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f4f6f9;
      color: #333;
    }
    header {
      background: #2874f0;
      color: white;
      padding: 15px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .logo {
      font-size: 22px;
      font-weight: bold;
      display: flex;
      align-items: center;
      gap: 6px;
    }
    .logo-icon {
      background: white;
      color: #2874f0;
      font-weight: bold;
      border-radius: 4px;
      padding: 4px 8px;
    }
    nav a {
      color: white;
      text-decoration: none;
      margin: 0 10px;
      font-weight: bold;
    }
    nav a:hover {
      text-decoration: underline;
    }
    .hero {
      text-align: center;
      padding: 80px 20px;
      background: white;
    }
    .hero h1 {
      font-size: 36px;
      margin-bottom: 10px;
      color: #2874f0;
    }
    .hero p {
      font-size: 18px;
      color: #555;
    }
    footer {
      background: #172337;
      color: white;
      text-align: center;
      padding: 15px;
      margin-top: 40px;
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <div class="logo">
      <div class="logo-icon">SS</div>
      STICKY SELLER
    </div>
    <nav>
      <a href="#">Home</a>
      <a href="#men">Men</a>
      <a href="#women">Women</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <!-- Hero Section -->
  <section class="hero">
    <h1>Welcome to STICKY SELLER</h1>
    <p>Your one-stop shop for Men & Women Fashion</p>
  </section>

  <!-- Footer -->
  <footer>
    <p>© <span id="year"></span> STICKY SELLER. All rights reserved.</p>
  </footer>

  <script>
    document.getElementById("year").textContent = new Date().getFullYear();
  </script>

</body>
</html>
