# Ex09 Event Registration Web Application
## Date: 2/12/26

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
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Event Registration</title>
<style>
*{margin:0; padding:0; box-sizing:border-box; font-family:'Segoe UI', Arial;}
body{background:#f5f3ff; display:flex; justify-content:center; align-items:center; min-height:100vh; padding:20px;}
.card{background:white; width:100%; max-width:850px; display:flex; border-radius:20px; overflow:hidden; box-shadow:0 10px 30px rgba(0,0,0,0.15);}
.left{background:#6a5acd; color:white; padding:35px; width:40%; display:flex; flex-direction:column; justify-content:center;}
.left h1{font-size:28px; margin-bottom:10px;}
.left p{font-size:14px; opacity:0.9; line-height:1.6;}
.left h3{margin-top:25px; font-size:16px;}
.left ul{margin-top:10px; list-style:none; font-size:14px; line-height:2;}
.right{padding:35px; width:60%;}
.right h2{color:#333; margin-bottom:5px;}
.right p{color:#777; font-size:13px; margin-bottom:20px;}
label{font-size:13px; font-weight:bold; color:#555; display:block; margin-bottom:5px; margin-top:12px;}
input, select{width:100%; padding:11px; border:1.5px solid #ddd; border-radius:8px; outline:none; font-size:14px;}
input:focus, select:focus{border-color:#6a5acd;}
.row{display:flex; gap:12px;}
.row div{flex:1;}
button{width:100%; padding:13px; margin-top:22px; background:#6a5acd; color:white; border:none; border-radius:10px; font-size:16px; font-weight:bold; cursor:pointer;}
button:hover{background:#5846c8;}
#msg{text-align:center; color:green; font-weight:bold; margin-top:12px; font-size:14px;}
@media(max-width:700px){.card{flex-direction:column;} .left,.right{width:100%;}}
</style>
</head>
<body>

<div class="card">
  <div class="left">
    <h1>🎉 Tech Fest 2026</h1>
    <p>Join us for an exciting day of workshops, coding, and fun! Register now to book your seat.</p>
    <h3>📅 Event Details</h3>
    <ul>
      <li>📍 CAMU College, Chennai</li>
      <li>🗓️ 28 May 2026</li>
      <li>⏰ 9:00 AM - 4:00 PM</li>
      <li>🎁 Certificates + Prizes</li>
    </ul>
  </div>

  <div class="right">
    <h2>Event Registration</h2>
    <p>Fill the form below to register for the event</p>

    <form onsubmit="register(event)">
      <label>Full Name</label>
      <input type="text" id="name" placeholder="Enter your name" required>

      <div class="row">
        <div>
          <label>Email</label>
          <input type="email" id="email" placeholder="Enter email" required>
        </div>
        <div>
          <label>Phone</label>
          <input type="tel" id="phone" placeholder="98765 43210" required>
        </div>
      </div>

      <div class="row">
        <div>
          <label>Department</label>
          <select id="dept">
            <option>CSE</option>
            <option>IT</option>
            <option>ECE</option>
            <option>EEE</option>
            <option>Other</option>
          </select>
        </div>
        <div>
          <label>Event</label>
          <select id="event">
            <option>Web Design</option>
            <option>Coding Contest</option>
            <option>Paper Presentation</option>
            <option>Quiz</option>
          </select>
        </div>
      </div>

      <label>No. of Participants</label>
      <input type="number" id="count" min="1" max="5" value="1">

      <button type="submit">Register Now →</button>
      <p id="msg"></p>
    </form>
  </div>
</div>

<script>
function register(e){
  e.preventDefault();
  let name = document.getElementById('name').value;
  let eventName = document.getElementById('event').value;
  document.getElementById('msg').innerText = "Thank You " + name + "! You are registered for " + eventName + " 🎉";
}
</script>

</body>
</html>

## OUTPUT:

<img width="1917" height="862" alt="Screenshot 2026-12-09 224329" src="https://github.com/user-attachments/assets/c0c01275-0cbf-4252-96c0-83158f3077cd" />

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
