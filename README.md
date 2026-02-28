# RevWear
Turn your car into wearable art. This project enables users to upload their vehicle, generate a custom apparel design, preview it live, and order it directly online.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>RevWear</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;600;800&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Inter', sans-serif;
    }

    body {
      background: #0f0f12;
      color: #ffffff;
      overflow-x: hidden;
    }

    header {
      background: linear-gradient(90deg, #111, #1c1c22);
      padding: 20px 60px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 1000;
      border-bottom: 1px solid #222;
    }

    header h1 {
      font-family: 'Orbitron', sans-serif;
      font-weight: 800;
      font-size: 26px;
      letter-spacing: 2px;
      color: #ff3c00;
    }

    nav a {
      margin-left: 30px;
      text-decoration: none;
      color: #fff;
      font-weight: 500;
      transition: 0.3s;
    }

    nav a:hover {
      color: #ff3c00;
    }

    section {
      padding: 80px 10%;
    }

    .hero {
      background: url("https://images.unsplash.com/photo-1503376780353-7e6692767b70") center/cover no-repeat;
      height: 90vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: flex-start;
    }

    .hero h2 {
      font-size: 50px;
      font-family: 'Orbitron', sans-serif;
      margin-bottom: 20px;
      text-shadow: 0 0 20px #000;
    }

    .hero p {
      font-size: 18px;
      max-width: 500px;
      margin-bottom: 30px;
    }

    .btn {
      padding: 12px 25px;
      background: #ff3c00;
      border: none;
      color: white;
      cursor: pointer;
      font-weight: 600;
      border-radius: 5px;
      transition: 0.3s;
    }

    .btn:hover {
      background: #ff5e2e;
    }

    .upload-box {
      background: #1a1a1f;
      padding: 40px;
      border-radius: 12px;
      border: 1px solid #333;
    }

    .upload-box input {
      margin: 20px 0;
      color: white;
    }

    .design-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      margin-top: 40px;
    }

    .design-card {
      background: #1a1a1f;
      padding: 20px;
      border-radius: 10px;
      border: 1px solid #333;
      text-align: center;
      transition: 0.3s;
    }

    .design-card:hover {
      transform: translateY(-5px);
      border-color: #ff3c00;
    }

    .design-card img {
      width: 100%;
      border-radius: 10px;
      margin-bottom: 15px;
    }

    .chat-box {
      background: #1a1a1f;
      padding: 30px;
      border-radius: 12px;
      border: 1px solid #333;
      max-width: 700px;
      margin: auto;
    }

    .chat-messages {
      height: 250px;
      overflow-y: auto;
      margin-bottom: 20px;
      border-bottom: 1px solid #333;
      padding-bottom: 10px;
    }

    .message {
      margin-bottom: 10px;
    }

    .user {
      color: #00c3ff;
    }

    .ai {
      color: #ff3c00;
    }

    footer {
      background: #111;
      text-align: center;
      padding: 30px;
      margin-top: 50px;
      border-top: 1px solid #222;
    }
  </style>
</head>
<body>

<header>
  <h1>REVWEAR</h1>
  <nav>
    <a href="#upload">Upload</a>
    <a href="#designs">Designs</a>
    <a href="#contact">AI Assistant</a>
  </nav>
</header>

<section class="hero">
  <h2>Turn Your Ride Into Wearable Art</h2>
  <p>Upload your vehicle photos and let our AI generate premium custom clothing designs.</p>
  <button class="btn" onclick="document.getElementById('upload').scrollIntoView()">Start Now</button>
</section>

<section id="upload">
  <h2>Upload Your Vehicle</h2>
  <div class="upload-box">
    <input type="file" id="vehicleImage" accept="image/*">
    <br>
    <button class="btn" onclick="generateDesigns()">Generate Designs</button>
  </div>
</section>

<section id="designs">
  <h2>Your AI Generated Designs</h2>
  <div class="design-grid" id="designGrid"></div>
</section>

<section id="contact">
  <h2>Contact RevWear AI Assistant</h2>
  <div class="chat-box">
    <div class="chat-messages" id="chatMessages"></div>
    <input type="text" id="chatInput" placeholder="Describe your design idea..." style="width:75%; padding:10px;">
    <button class="btn" onclick="sendMessage()">Send</button>
  </div>
</section>

<footer>
  <p>© 2026 RevWear. All rights reserved.</p>
</footer>

<script>
  function generateDesigns() {
    const grid = document.getElementById("designGrid");
    grid.innerHTML = "";

    const sampleDesigns = [
      "https://images.unsplash.com/photo-1549924231-f129b911e442",
      "https://images.unsplash.com/photo-1502877338535-766e1452684a",
      "https://images.unsplash.com/photo-1492144534655-ae79c964c9d7"
    ];

    sampleDesigns.forEach(src => {
      const card = document.createElement("div");
      card.className = "design-card";
      card.innerHTML = `
        <img src="${src}" alt="Generated Design">
        <button class="btn" onclick="alert('Added to cart!')">Select Design</button>
      `;
      grid.appendChild(card);
    });
  }

  function sendMessage() {
    const input = document.getElementById("chatInput");
    const messages = document.getElementById("chatMessages");

    if (input.value.trim() === "") return;

    const userMsg = document.createElement("div");
    userMsg.className = "message user";
    userMsg.innerText = "You: " + input.value;
    messages.appendChild(userMsg);

    const aiMsg = document.createElement("div");
    aiMsg.className = "message ai";

    setTimeout(() => {
      aiMsg.innerText = "RevWear AI: 🔥 Great choice! I’ll generate aggressive street-style, minimal outline, and neon cyberpunk versions of your vehicle design.";
      messages.appendChild(aiMsg);
      messages.scrollTop = messages.scrollHeight;
    }, 800);

    input.value = "";
  }
</script>

</body>
</html>
