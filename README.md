<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Kindergarten Student Statistics</title>
  <link href="https://fonts.googleapis.com/css2?family=Fredoka+One&family=Quicksand:wght@500&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Quicksand', sans-serif;
      background: linear-gradient(135deg, #FFD0EC 0%, #A4F6A5 100%);
      margin: 0;
      min-height: 100vh;
      color: #3b2e2a;
    }
    header {
      background: #FFE066;
      text-align: center;
      padding: 2rem 1rem 1rem 1rem;
      border-bottom: 4px solid #f7b2b7;
      box-shadow: 0 3px 12px rgba(255, 224, 102, 0.15);
    }
    header h1 {
      font-family: 'Fredoka One', cursive;
      font-size: 2.8rem;
      color: #FF7A7A;
      margin: 0;
      letter-spacing: 1px;
    }
    nav {
      margin-top: 1rem;
      display: flex;
      justify-content: center;
      gap: 1.5rem;
    }
    nav a {
      background: #FFB8B8;
      padding: 0.8rem 1.5rem;
      border-radius: 1.5rem;
      font-weight: 700;
      color: #fff;
      text-decoration: none;
      box-shadow: 0 2px 8px rgba(247, 178, 183, 0.15);
      transition: background 0.2s;
    }
    nav a:hover {
      background: #FA7D7D;
    }
    main {
      padding: 2rem;
      max-width: 900px;
      margin: auto;
    }
    section {
      margin: 2rem 0;
    }
    .infographics {
      display: flex;
      flex-wrap: wrap;
      gap: 2.5rem;
      justify-content: center;
    }
    .card {
      background: #FFF8EB;
      border-radius: 2rem;
      box-shadow: 0 3px 12px rgba(255, 224, 102, 0.12);
      padding: 1.7rem 2rem;
      min-width: 240px;
      max-width: 300px;
      flex: 1;
      text-align: center;
      position: relative;
    }
    .card .emoji {
      font-size: 2.6rem;
      margin-bottom: 0.6rem;
    }
    .card h2 {
      font-size: 1.2rem;
      margin: 0.3rem 0 1rem 0;
      color: #FF8E5E;
      font-family: 'Fredoka One', cursive;
    }
    .card .stat {
      font-size: 2.2rem;
      font-weight: 600;
      color: #5CD6A9;
    }
    .trend {
      font-size: 1rem;
      font-weight: 500;
      margin-top: 0.3rem;
      color: #FF8E5E;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 0.3rem;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      background: #FFF8EB;
      border-radius: 1rem;
      overflow: hidden;
      margin-bottom: 1rem;
    }
    th, td {
      padding: 0.7rem;
      text-align: center;
      border-bottom: 1px solid #FAD9BD;
    }
    th {
      background: #FFE5B8;
      font-family: 'Fredoka One', cursive;
      color: #FF8E5E;
    }
    .submit-form {
      background: #FFF3F3;
      border-radius: 2rem;
      box-shadow: 0 2px 8px rgba(255, 184, 184, 0.11);
      padding: 2rem;
      max-width: 400px;
      margin: 1rem auto;
    }
    .submit-form label {
      display: block;
      margin: 1rem 0 0.3rem 0;
      font-weight: 600;
      color: #FF8E5E;
    }
    .submit-form input, .submit-form select, .submit-form textarea {
      width: 100%;
      padding: 0.7rem;
      border-radius: 1rem;
      border: 1px solid #FFD0EC;
      font-size: 1.05rem;
      background: #FFF;
      margin-bottom: 0.5rem;
    }
    .submit-form button {
      background: #A4F6A5;
      color: #3b2e2a;
      font-weight: 700;
      border: none;
      border-radius: 1.5rem;
      padding: 0.7rem 2rem;
      margin-top: 1rem;
      cursor: pointer;
      box-shadow: 0 2px 8px rgba(164, 246, 165, 0.12);
      font-size: 1rem;
      transition: background 0.2s;
    }
    .submit-form button:hover {
      background: #5CD6A9;
    }
    /* Cute illustrations */
    .bg-deco {
      position: absolute;
      top: 8px; right: 12px;
      width: 48px; height: 48px;
      background: url('https://cdn.pixabay.com/photo/2014/04/02/17/07/bear-308897_1280.png') no-repeat center center / 45px 45px;
      opacity: 0.25;
    }
    @media (max-width: 800px) {
      main { padding: 1rem; }
      .infographics { gap: 1.2rem; }
      .card { min-width: 180px; max-width: 225px; padding: 1.1rem 0.8rem; }
    }
  </style>
</head>
<body>
  <header>
    <h1>Kindergarten Student Statistics</h1>
    <nav>
      <a href="#overview">Overview</a>
      <a href="#infographics">Infographics</a>
      <a href="#submit">Record Incident</a>
    </nav>
  </header>
  <main>
    <section id="overview">
      <h2 style="font-family:'Fredoka One',cursive;color:#FF8E5E;">👋 Welcome!</h2>
      <p>
        Here you can view and record important statistics about our students without revealing personal details.
        We use <strong>Student ID numbers only</strong> for privacy. Review trends and rates for allergies, behaviors, illnesses, and accident reports.
        Teachers and administrators can record new incidents below.
      </p>
    </section>

    <section id="infographics">
      <h2 style="font-family:'Fredoka One',cursive;color:#5CD6A9;">🧸 Student Infographics</h2>

      <div class="infographics">
        <!-- Example card: allergies statistics -->
        <div class="card">
          <span class="emoji">🍓</span>
          <h2>Allergy Cases</h2>
          <div class="stat" id="allergyStat">12</div>
          <div class="trend" id="allergyTrend">▲ 2 this month</div>
          <div class="bg-deco"></div>
        </div>
        <!-- Example card: monitored behaviors -->
        <div class="card">
          <span class="emoji">🤔</span>
          <h2>Monitored Behaviors</h2>
          <div class="stat" id="behaviorStat">8</div>
          <div class="trend" id="behaviorTrend">▼ 1 this month</div>
          <div class="bg-deco" style="background-image:url('https://cdn.pixabay.com/photo/2016/03/31/20/43/chick-1295444_1280.png');"></div>
        </div>
        <!-- Example card: illness reports -->
        <div class="card">
          <span class="emoji">🤒</span>
          <h2>Illness Reports</h2>
          <div class="stat" id="illnessStat">5</div>
          <div class="trend" id="illnessTrend">– no change</div>
          <div class="bg-deco" style="background-image:url('https://cdn.pixabay.com/photo/2012/04/11/16/39/ladybug-28351_1280.png');"></div>
        </div>
        <!-- Example card: accident reports -->
        <div class="card">
          <span class="emoji">🩹</span>
          <h2>Accident Reports</h2>
          <div class="stat" id="accidentStat">3</div>
          <div class="trend" id="accidentTrend">▲ 1 this month</div>
          <div class="bg-deco" style="background-image:url('https://cdn.pixabay.com/photo/2014/04/03/10/46/boy-312164_1280.png');"></div>
        </div>
      </div>

      <div style="margin-top:2.5rem;">
        <h3 style="font-family:'Fredoka One',cursive;color:#FF8E5E;">📊 Incident List by Student ID</h3>
        <table>
          <thead>
            <tr>
              <th>Student ID</th>
              <th>Allergy</th>
              <th>Monitored Behavior</th>
              <th>Illness Report</th>
              <th>Accident Report</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>1001</td>
              <td>Peanut</td>
              <td>Shy</td>
              <td>-</td>
              <td>-</td>
            </tr>
            <tr>
              <td>1005</td>
              <td>-</td>
              <td>Restless</td>
              <td>Fever</td>
              <td>-</td>
            </tr>
            <tr>
              <td>1012</td>
              <td>Egg</td>
              <td>-</td>
              <td>Cold</td>
              <td>Scraped knee</td>
            </tr>
            <tr>
              <td>1033</td>
              <td>-</td>
              <td>-</td>
              <td>-</td>
              <td>-</td>
            </tr>
            <!-- Add more rows as needed -->
          </tbody>
        </table>
      </div>
    </section>

    <section id="submit">
      <h2 style="font-family:'Fredoka One',cursive;color:#5CD6A9;">✏️ Record New Incident</h2>
      <form class="submit-form" id="incidentForm">
        <label for="studentId">Student ID</label>
        <input type="number" min="1000" max="9999" id="studentId" name="studentId" required>

        <label for="incidentType">Incident Type</label>
        <select id="incidentType" name="incidentType" required>
          <option value="">Select...</option>
          <option value="Allergy">Allergy</option>
          <option value="Behavior">Monitored Behavior</option>
          <option value="Illness">Illness Report</option>
          <option value="Accident">Accident Report</option>
        </select>

        <label for="details">Details</label>
        <textarea rows="2" id="details" name="details" placeholder="Describe the incident..." required></textarea>

        <button type="submit">Submit</button>
      </form>
      <div id="formStatus" style="text-align:center;color:#FF8E5E;font-weight:bold;"></div>
    </section>
  </main>

  <footer style="background:#FFE066;border-top:3px solid #FAD9BD;text-align:center;padding:1rem 0;font-family:'Fredoka One',cursive;">
    &copy; 2025 Kindergarten Statistics. Sweetly designed for our little stars!
  </footer>

  <script>
    // For demo: simple form handler (does not persist data, just shows success)
    document.getElementById('incidentForm').onsubmit = function(e) {
      e.preventDefault();
      document.getElementById('formStatus').textContent = 'Thank you! Incident recorded.';
      setTimeout(() => { document.getElementById('formStatus').textContent = ''; }, 2200);
      e.target.reset();
    };

    // For visual trends, you could connect to real data, but here are placeholder values and emojis
    // Optionally, randomize some stats for demo
  </script>
</body>
</html>
