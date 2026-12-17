# Ex08 Event Registration Web Application
## Date:
5/12/26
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
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CELZANA Cultural Registration</title>
  <style>
    :root {
      --teal: #1ba39c;
      --pink: #ff6b8a;
      --purple: #9b75d1;
      --blue: #4c84c4;
      --cyan: #5ab7b2;
      --ink: #f8f4e8;
      --gold: #eacb83;
      --surface: #171c2c;
      --field: #252c41;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      padding: 30px;
      background:
        radial-gradient(circle at 15% 10%, rgb(155 117 209 / 18%), transparent 28rem),
        radial-gradient(circle at 85% 85%, rgb(27 163 156 / 14%), transparent 26rem),
        #0d1120;
      color: var(--ink);
      font-family: Arial, Helvetica, sans-serif;
    }

    .screens {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 40px;
    }

    .phone {
      width: 390px;
      height: 844px;
      padding: 36px 28px 40px;
      display: flex;
      flex-direction: column;
      align-items: center;
      background: var(--surface);
      box-shadow: 0 18px 45px rgb(0 0 0 / 38%);
      border: 1px solid rgb(234 203 131 / 18%);
      border-radius: 18px;
      overflow: hidden;
    }

    .logo {
      width: 230px;
      height: 76px;
      display: flex;
      align-items: center;
      justify-content: center;
      background: #20263a;
      border: 2px solid var(--gold);
      color: var(--gold);
      font-size: 14px;
      font-weight: 700;
      letter-spacing: 2px;
    }

    h1 {
      margin: 40px 0 0;
      font-size: 24px;
      line-height: 1.25;
      letter-spacing: 1px;
      text-align: center;
    }

    .spacer { flex: 1; }

    button {
      width: 220px;
      height: 52px;
      border: 0;
      color: #fff;
      font: 700 18px Arial, Helvetica, sans-serif;
      cursor: pointer;
      border-radius: 8px;
      box-shadow: 0 8px 18px rgb(0 0 0 / 18%);
    }

    button:active { transform: translateY(1px); }
    .teal { background: var(--teal); }
    .pink { background: var(--pink); }
    .purple { background: var(--purple); }
    .blue { background: var(--blue); }
    .cyan { background: var(--cyan); }
    .dark { background: #090d18; }

    .icon {
      width: 170px;
      height: 170px;
      margin-top: 48px;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 50%;
      background: linear-gradient(145deg, #30243f, #242a43);
      border: 2px solid rgb(255 107 138 / 45%);
      box-shadow: 0 16px 35px rgb(0 0 0 / 24%);
    }

    .list {
      width: 100%;
      margin-top: 36px;
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .row {
      display: flex;
      align-items: center;
      gap: 16px;
    }

    .row input {
      width: 26px;
      height: 26px;
      margin: 0;
      accent-color: var(--ink);
      cursor: pointer;
    }

    .row label {
      height: 56px;
      flex: 1;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #fff;
      font-size: 17px;
      cursor: pointer;
      border-radius: 8px;
      box-shadow: 0 8px 16px rgb(0 0 0 / 18%);
    }

    form {
      width: 100%;
      flex: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    .field { width: 100%; }

    .field label {
      display: block;
      margin-bottom: 6px;
      color: var(--gold);
      font-size: 15px;
    }

    .field input {
      width: 100%;
      height: 44px;
      margin-bottom: 14px;
      padding: 0 12px;
      border: 0;
      background: var(--field);
      color: var(--ink);
      border: 1px solid rgb(234 203 131 / 12%);
      border-radius: 6px;
      font: 16px Arial, Helvetica, sans-serif;
    }

    .registration-title {
      margin: 24px 0 20px;
      color: var(--pink);
    }

    @media (max-width: 900px) {
      body { padding: 20px; }
    }

    @media (max-width: 430px) {
      body { padding: 0; background: #0d1120; }
      .screens { gap: 0; }
      .phone {
        width: 100vw;
        height: 100vh;
        min-height: 844px;
        box-shadow: none;
      }
    }
  </style>
</head>
<body>
  <main class="screens">
    <section class="phone" aria-label="Welcome">
      <div class="logo">CELZANA COLLEGE</div>
      <h1 style="margin-top: 56px">CELZANA<br>CULTURAL EVENTS</h1>
      <div class="icon" aria-label="Music">
        <svg width="100" height="100" viewBox="0 0 24 24" fill="none" stroke="#ff6b8a"
             stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" role="img"
             aria-label="Music note">
          <path d="M9 18V5l12-2v13"/>
          <circle cx="6" cy="18" r="3"/>
          <circle cx="18" cy="16" r="3"/>
        </svg>
      </div>
      <div class="spacer"></div>
      <button class="teal" type="button" id="loginButton">LOGIN</button>
      <button class="purple" type="button" style="margin-top: 16px" id="registerButton">REGISTER</button>
    </section>

    <section class="phone" aria-label="Select an event">
      <div class="logo">CELZANA COLLEGE</div>
      <h1>SELECT AN EVENT</h1>
      <div class="list">
        <div class="row">
          <input type="radio" name="event" id="e1" value="Vocal Performance — Solo" checked>
          <label for="e1" class="teal">Vocal Performance — Solo</label>
        </div>
        <div class="row">
          <input type="radio" name="event" id="e2" value="Fusion Band">
          <label for="e2" class="pink">Fusion Band</label>
        </div>
        <div class="row">
          <input type="radio" name="event" id="e3" value="Classical Dance">
          <label for="e3" class="purple">Classical Dance</label>
        </div>
        <div class="row">
          <input type="radio" name="event" id="e4" value="Contemporary Dance Crew">
          <label for="e4" class="blue">Contemporary Dance Crew</label>
        </div>
        <div class="row">
          <input type="radio" name="event" id="e5" value="Fashion Showcase">
          <label for="e5" class="cyan">Fashion Showcase</label>
        </div>
      </div>
      <div class="spacer"></div>
      <button class="dark" type="button" id="nextButton">NEXT</button>
    </section>

    <section class="phone" aria-label="Registration">
      <div class="logo">CELZANA COLLEGE</div>
      <h1 class="registration-title">REGISTRATION</h1>
      <form id="registrationForm">
        <div class="field"><label for="firstName">First Name</label><input id="firstName" name="firstName" required></div>
        <div class="field"><label for="lastName">Last Name</label><input id="lastName" name="lastName" required></div>
        <div class="field"><label for="registerNumber">Register Number</label><input id="registerNumber" name="registerNumber" required></div>
        <div class="field"><label for="email">Email ID</label><input id="email" name="email" type="email" required></div>
        <div class="field"><label for="phone">Phone Number</label><input id="phone" name="phone" type="tel" required></div>
        <div class="field"><label for="selectedEvent">Selected Event</label><input id="selectedEvent" name="selectedEvent" readonly></div>
        <div class="spacer"></div>
        <button type="submit" class="blue">SUBMIT</button>
      </form>
    </section>
  </main>

  <script>
    const eventInput = document.querySelector("#selectedEvent");
    const checkedEvent = () => document.querySelector('input[name="event"]:checked').value;
    eventInput.value = checkedEvent();

    document.querySelectorAll('input[name="event"]').forEach((radio) => {
      radio.addEventListener("change", () => {
        eventInput.value = checkedEvent();
      });
    });

    document.querySelector("#nextButton").addEventListener("click", () => {
      eventInput.value = checkedEvent();
      document.querySelector('[aria-label="Registration"]').scrollIntoView({ behavior: "smooth", block: "center" });
    });

    document.querySelector("#registerButton").addEventListener("click", () => {
      document.querySelector('[aria-label="Select an event"]').scrollIntoView({ behavior: "smooth", block: "center" });
    });

    document.querySelector("#loginButton").addEventListener("click", () => {
      alert("Login selected");
    });

    document.querySelector("#registrationForm").addEventListener("submit", (event) => {
      event.preventDefault();
      alert("Registration submitted successfully!");
    });
  </script>
</body>
</html>

```

## OUTPUT:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/165934de-3928-4239-9593-f9aeb5da57c7" />

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
