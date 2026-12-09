# Ex09 Event Registration Web Application
## Date: 03/12/2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Event Registration</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header class="navbar">
    <h1 class="logo">EVENT HUB</h1>
    <nav>
      <a href="#">Home</a>
      <a href="#">Events</a>
      <a href="#register">Register</a>
    </nav>
  </header>

  <section class="hero">
    <h2>Tech Fest 2026</h2>
    <p>Join us for workshops, talks and competitions.</p>
    <a href="#register" class="btn">Register Now</a>
  </section>

  <section class="form-section" id="register">
    <div class="card" id="formCard">
      <h3>Event Registration</h3>
      <form id="regForm">
        <label for="name">Full Name</label>
        <input type="text" id="name" placeholder="Enter your name" required />

        <label for="email">Email</label>
        <input type="email" id="email" placeholder="Enter your email" required />

        <label for="phone">Phone</label>
        <input type="tel" id="phone" placeholder="10-digit number" pattern="[0-9]{10}" required />

        <label for="event">Select Event</label>
        <select id="event" required>
          <option value="">-- Choose --</option>
          <option>Hackathon</option>
          <option>Web Design Workshop</option>
          <option>Paper Presentation</option>
        </select>

        <button type="submit" class="btn">Register</button>
      </form>
    </div>

    <div class="card success" id="successCard" hidden>
      <h3>Registration Successful ✔</h3>
      <p id="successMsg"></p>
    </div>
  </section>

  <footer>© 2026 EventHub. All rights reserved.</footer>
  <script src="script.js"></script>
</body>
</html>

## OUTPUT:
<img width="1917" height="1023" alt="Screenshot 2026-12-09 194258" src="https://github.com/user-attachments/assets/9b092933-420f-4423-8eab-066b8555e6a9" />

<img width="1893" height="787" alt="Screenshot 2026-12-09 194320" src="https://github.com/user-attachments/assets/feaf0eca-6649-42b3-8da6-a21f3205dc89" />

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.