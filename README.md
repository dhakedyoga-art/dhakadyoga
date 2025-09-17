<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Dhakedyoga | Yoga for Wellness</title>
  <style>
    /* Reset */
    * {margin: 0; padding: 0; box-sizing: border-box;}

    body {
      font-family: Arial, sans-serif;
      background: #f9fdfb;
      color: #333;
      line-height: 1.6;
    }

    /* Header */
    header {
      background: #2e8b57;
      color: white;
      padding: 20px 0;
      text-align: center;
      position: sticky;
      top: 0;
      z-index: 1000;
    }

    header h1 {
      margin-bottom: 10px;
      font-size: 2rem;
    }

    nav a {
      color: white;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
      transition: 0.3s;
    }

    nav a:hover {
      color: #ffeaa7;
    }
    /* Hero Section */
    .hero {
      background: url('https://images.unsplash.com/photo-1552058544-f2b08422138a?ixlib=rb-4.0.3&auto=format&fit=crop&w=1600&q=80') no-repeat center center/cover;
      color: white;
      text-align: center;
      padding: 100px 20px;
    }

    .hero h1 {
      font-size: 3rem;
      margin-bottom: 20px;
      text-shadow: 2px 2px 5px #000;
    }

    .hero p {
      font-size: 1.2rem;
      margin-bottom: 30px;
      text-shadow: 1px 1px 3px #000;
    }

    .btn {
      padding: 12px 25px;
      background: #ffeaa7;
      color: #2e8b57;
      text-decoration: none;
      font-weight: bold;
      border-radius: 8px;
      transition: 0.3s;
    }

    .btn:hover {
      background: #2e8b57;
      color: white;
    }

    /* Sections */
    section {
      padding: 60px 20px;
      max-width: 1000px;
      margin: auto;
    }

    section h2 {
      text-align: center;
      margin-bottom: 20px;
      font-size: 2rem;
      color: #2e8b57;
    }

    section p {
      text-align: center;
      margin-bottom: 20px;
    }

    /* Classes Section */
    .classes ul {
      list-style: none;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      padding: 0;
    }

    .classes li {
      background: #eaf6f0;
      padding: 20px;
      border-radius: 10px;
      text-align: center;
      font-size: 1.1rem;
      font-weight: bold;
      box-shadow: 0 4px 6px rgba(0,0,0,0.1);
      transition: 0.3s;
    }

    .classes li:hover {
      transform: scale(1.05);
    }

    /* Gallery */
    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 15px;
    }

    .gallery img {
      width: 100%;
      border-radius: 10px;
      box-shadow: 0 3px 5px rgba(0,0,0,0.2);
      transition: 0.3s;
    }

    .gallery img:hover {
      transform: scale(1.05);
    }

    /* Contact */
    .contact-info {
      text-align: center;
      font-size: 1.1rem;
    }

    .contact-info a {
      color: #2e8b57;
      text-decoration: none;
      font-weight: bold;
    }

    /* Footer */
    footer {
      background: #2e8b57;
      color: white;
      text-align: center;
      padding: 20px;
      margin-top: 40px;
    }

    footer p {
      margin: 5px 0;
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <h1>Dhakedyoga</h1>
    <nav>
      <a href="#about">About</a>
      <a href="#classes">Classes</a>
      <a href="#gallery">Gallery</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <!-- Hero Section -->
  <section class="hero">
    <h1>Find Balance, Strength & Peace</h1>
    <p>Welcome to Dhakedyoga – where ancient yoga practices meet modern lifestyle.</p>
    <a href="#contact" class="btn">Join a Class</a>
  </section>

  <!-- About Section -->
  <section id="about">
    <h2>About Us</h2>
    <p>Dhakedyoga was founded to spread the true essence of yoga. Our mission is to help people achieve physical fitness, inner peace, and holistic wellness through authentic yoga practices. We believe yoga is not just exercise, but a lifestyle that brings harmony to body, mind, and soul.</p>
  </section>

  <!-- Classes Section -->
  <section id="classes" class="classes">
    <h2>Our Classes</h2>
    <ul>
      <li>🧘 Yoga for Beginners – step-by-step guidance</li>
      <li>💪 Advanced Yoga Practice – deepen your flow</li>
      <li>🧘‍♀️ Meditation & Relaxation – stress relief & peace</li>
      <li>🌿 Yoga for Weight Loss & PCOD</li>
      <li>🌸 Yoga for Migraine & Stress Relief</li>
    </ul>
  </section>

  <!-- Gallery Section -->
  <section id="gallery">
    <h2>Gallery</h2>
    <div class="gallery">
      <img src="https://images.unsplash.com/photo-1588286840104-8957b019727f?auto=format&fit=crop&w=800&q=80" alt="Yoga Pose">
      <img src="https://images.unsplash.com/photo-1554306274-f23873d9a26a?auto=format&fit=crop&w=800&q=80" alt="Meditation">
      <img src="https://images.unsplash.com/photo-1554344728-77cf90d9ed26?auto=format&fit=crop&w=800&q=80" alt="Yoga Class">
    </div>
  </section>

  <!-- Contact Section -->
  <section id="contact">
    <h2>Contact Us</h2>
    <div class="contact-info">
      <p>📱 WhatsApp: <a href="https://wa.me/91XXXXXXXXXX">Chat with us</a></p>
      <p>📧 Email: dhakedyoga@email.com</p>
      <p>📍 Location: Indore, India</p>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <p>&copy; 2025 Dhakedyoga | All Rights Reserved</p>
    <p>Made with ❤️ for Yoga & Wellness</p>
  </footer>

</body>
</html>
