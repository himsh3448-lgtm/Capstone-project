<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Explore unforgettable holidays with WanderWay Travel Agency.">
  <title>WanderWay | Explore the World</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <nav class="navbar container" aria-label="Main navigation">
      <a class="logo" href="#home">Wander<span>Way</span></a>
      <input type="checkbox" id="menu-toggle" class="menu-toggle" aria-label="Toggle navigation">
      <label for="menu-toggle" class="menu-icon" aria-hidden="true">☰</label>
      <ul class="nav-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#destinations">Destinations</a></li>
        <li><a href="#packages">Packages</a></li>
        <li><a href="#about">About</a></li>
        <li><a class="nav-button" href="#contact">Book a Trip</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="hero-content container">
        <p class="eyebrow">YOUR JOURNEY STARTS HERE</p>
        <h1>Discover places<br>you'll <span>never forget.</span></h1>
        <p class="hero-description">From peaceful beaches to exciting mountain escapes, let us plan a journey made just for you.</p>
        <a class="button button-primary" href="#packages">Explore Packages</a>
      </div>
    </section>
    <section class="search-section container" aria-label="Find a trip">
      <form class="search-panel" action="#packages" method="get">
        <div class="field">
          <label for="destination">Destination</label>
          <select id="destination" name="destination">
            <option value="">Choose a place</option>
            <option>Goa</option>
            <option>Manali</option>
            <option>Jaipur</option>
            <option>Kerala</option>
          </select>
        </div>
        <div class="field">
          <label for="travel-date">Travel date</label>
          <input type="date" id="travel-date" name="travel-date">
        </div>
        <div class="field">
          <label for="travellers">Travellers</label>
          <select id="travellers" name="travellers">
            <option>1 Traveller</option>
            <option>2 Travellers</option>
            <option>3 Travellers</option>
            <option>4+ Travellers</option>
          </select>
        </div>
        <button class="button button-dark" type="submit">Find Trips</button>
      </form>
    </section>
    <section class="section container" id="destinations">
      <div class="section-heading">
        <div>
          <p class="eyebrow">CHOOSE YOUR NEXT ADVENTURE</p>
          <h2>Popular destinations</h2>
        </div>
        <p>Beautiful places, unforgettable memories.</p>
      </div>
      <div class="destination-grid">
        <article class="destination-card">
          <img src="https://images.unsplash.com/photo-1512343879784-a960bf40e7f2?auto=format&fit=crop&w=900&q=85" alt="Beautiful tropical beach in Goa">
          <div class="card-caption"><h3>Goa</h3><p>Beaches &amp; sunshine</p></div>
        </article>
        <article class="destination-card">
          <img src="https://images.unsplash.com/photo-1626621341517-bbf3d9990a23?auto=format&fit=crop&w=900&q=85" alt="Snow-covered mountains in Manali">
          <div class="card-caption"><h3>Manali</h3><p>Mountains &amp; adventure</p></div>
        </article>
        <article class="destination-card">
          <img src="https://images.unsplash.com/photo-1599661046827-dacff0c0f09a?auto=format&fit=crop&w=900&q=85" alt="Hawa Mahal palace in Jaipur">
          <div class="card-caption"><h3>Jaipur</h3><p>Culture &amp; heritage</p></div>
        </article>
        <article class="destination-card">
          <img src="https://images.unsplash.com/photo-1602216056096-3b40cc0c9944?auto=format&fit=crop&w=900&q=85" alt="Green Kerala backwaters">
          <div class="card-caption"><h3>Kerala</h3><p>Backwaters &amp; nature</p></div>
        </article>
      </div>
    </section>
    <section class="packages-section" id="packages">
      <div class="container section">
        <div class="section-heading">
          <div>
            <p class="eyebrow">HANDPICKED FOR YOU</p>
            <h2>Featured travel packages</h2>
          </div>
          <p>Great experiences for every kind of traveller.</p>
        </div>
        <div class="package-grid">
          <article class="package-card">
            <img src="https://images.unsplash.com/photo-1512343879784-a960bf40e7f2?auto=format&fit=crop&w=900&q=85" alt="Goa beach holiday">
            <div class="package-body">
              <p class="package-tag">3 DAYS / 2 NIGHTS</p>
              <h3>Goa Beach Escape</h3>
              <p>Relax on golden beaches, enjoy local food and explore the coastline.</p>
              <div class="package-bottom"><strong>₹8,999 <small>/ person</small></strong><a href="#contact">View details →</a></div>
            </div>
          </article>
          <article class="package-card">
            <img src="https://images.unsplash.com/photo-1626621341517-bbf3d9990a23?auto=format&fit=crop&w=900&q=85" alt="Manali mountain holiday">
            <div class="package-body">
              <p class="package-tag">5 DAYS / 4 NIGHTS</p>
              <h3>Manali Mountain Trip</h3>
              <p>Discover snowy views, mountain roads and exciting outdoor activities.</p>
              <div class="package-bottom"><strong>₹14,499 <small>/ person</small></strong><a href="#contact">View details →</a></div>
            </div>
          </article>
          <article class="package-card">
            <img src="https://images.unsplash.com/photo-1602216056096-3b40cc0c9944?auto=format&fit=crop&w=900&q=85" alt="Kerala nature holiday">
            <div class="package-body">
              <p class="package-tag">4 DAYS / 3 NIGHTS</p>
              <h3>Kerala Nature Retreat</h3>
              <p>Enjoy calm backwaters, lush greenery and a peaceful houseboat stay.</p>
              <div class="package-bottom"><strong>₹11,999 <small>/ person</small></strong><a href="#contact">View details →</a></div>
            </div>
          </article>
        </div>
      </div>
    </section>
    <section class="about-section section container" id="about">
      <div class="about-image">
        <img src="https://images.unsplash.com/photo-1488646953014-85cb44e25828?auto=format&fit=crop&w=1000&q=85" alt="Travel essentials including a map and camera">
        <div class="experience-badge"><strong>10+</strong><span>Years of<br>experience</span></div>
      </div>
      <div class="about-copy">
        <p class="eyebrow">WHY TRAVEL WITH US?</p>
        <h2>We make every journey feel special.</h2>
        <p>WanderWay is a travel agency created for curious explorers. We help you plan comfortable, memorable and budget-friendly holidays.</p>
        <ul class="benefit-list">
          <li>✓ Carefully planned travel itineraries</li>
          <li>✓ Friendly support before and during your trip</li>
          <li>✓ Packages for families, friends and solo travellers</li>
        </ul>
        <a class="button button-primary" href="#contact">Plan Your Holiday</a>
      </div>
    </section>
    <section class="testimonial-section">
      <div class="container testimonial">
        <p class="eyebrow">TRAVELLER STORIES</p>
        <h2>“The trip was smooth, beautiful and perfectly planned!”</h2>
        <p class="reviewer">— A happy WanderWay traveller</p>
      </div>
    </section>
    <section class="section container contact-section" id="contact">
      <div class="contact-intro">
        <p class="eyebrow">LET'S PLAN YOUR NEXT TRIP</p>
        <h2>Have a destination in mind?</h2>
        <p>Send us your details and our travel team will help you plan your holiday.</p>
        <p><strong>Email:</strong> hello@wanderway.example</p>
        <p><strong>Phone:</strong> +91 98765 43210</p>
      </div>
      <form class="contact-form" action="#" method="post">
        <div class="form-row">
          <div class="field"><label for="name">Full name</label><input type="text" id="name" name="name" placeholder="Your name" required></div>
          <div class="field"><label for="email">Email address</label><input type="email" id="email" name="email" placeholder="you@example.com" required></div>
        </div>
        <div class="field"><label for="interest">Interested destination</label>
          <select id="interest" name="interest" required>
            <option value="">Select destination</option><option>Goa</option><option>Manali</option><option>Jaipur</option><option>Kerala</option><option>Other</option>
          </select>
        </div>
        <div class="field"><label for="message">Your message</label><textarea id="message" name="message" rows="4" placeholder="Tell us about your travel plans..."></textarea></div>
        <button class="button button-primary" type="submit">Send Inquiry</button>
      </form>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container footer-content">
      <a class="logo footer-logo" href="#home">Wander<span>Way</span></a>
      <p>Explore more. Worry less. Make memories.</p>
      <p class="copyright">© 2026 WanderWay Travel Agency. Student project demo.</p>
    </div>
  </footer>
</body>
</html>
