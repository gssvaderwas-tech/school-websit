<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>राजकीय उच्च माध्यमिक विद्यालय वडेरवास</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background: #f5f5f5;
    }
    header {
      background: #004080;
      color: white;
      text-align: center;
      padding: 20px;
    }
    nav {
      background: #0066cc;
      padding: 10px;
      text-align: center;
    }
    nav a {
      color: white;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
    }
    section {
      padding: 20px;
      background: white;
      margin: 15px;
      border-radius: 8px;
      box-shadow: 0 0 5px rgba(0,0,0,0.1);
    }
    footer {
      background: #004080;
      color: white;
      text-align: center;
      padding: 10px;
      margin-top: 20px;
    }
    .gallery img {
      width: 200px;
      height: 150px;
      margin: 10px;
      border-radius: 6px;
      box-shadow: 0 0 5px rgba(0,0,0,0.3);
    }
    .notice-board {
      background: #fff3cd;
      border: 1px solid #ffeeba;
      padding: 15px;
      border-radius: 8px;
      height: 120px;
      overflow: hidden;
    }
    .news {
      background: #e9f7ef;
      border: 1px solid #c3e6cb;
      padding: 15px;
      border-radius: 8px;
      height: 100px;
      overflow: hidden;
    }
    marquee {
      font-weight: bold;
      color: #004080;
    }
    form input, form textarea, form select, form button {
      display: block;
      width: 100%;
      margin: 8px 0;
      padding: 10px;
      border-radius: 6px;
      border: 1px solid #ccc;
    }
    form button {
      background: #004080;
      color: white;
      border: none;
      cursor: pointer;
    }
    form button:hover {
      background: #0066cc;
    }
  </style>
</head>
<body>
  <header>
    <h1>राजकीय उच्च माध्यमिक विद्यालय वडेरवास</h1>
    <p>शाला दर्पण कोड: 221457</p>
  </header>

  <nav>
    <a href="#home">होम</a>
    <a href="#about">हमारे बारे में</a>
    <a href="#staff">स्टाफ</a>
    <a href="#students">विद्यार्थी</a>
    <a href="#gallery">गैलरी</a>
    <a href="#notices">नोटिस बोर्ड</a>
    <a href="#news">न्यूज़</a>
    <a href="#admission">प्रवेश फॉर्म</a>
    <a href="#result">रिज़ल्ट</a>
    <a href="#feedback">फीडबैक</a>
    <a href="#contact">संपर्क करें</a>
    <a href="#admin">एडमिन लॉगिन</a>
  </nav>

  <section id="home">
    <h2>स्वागत है</h2>
    <p>हमारा विद्यालय शिक्षा, संस्कार और संस्कृति का केंद्र है।</p>
  </section>

  <section id="about">
    <h2>हमारे बारे में</h2>
    <p>राजकीय उच्च माध्यमिक विद्यालय वडेरवास की स्थापना विद्यार्थियों को गुणवत्तापूर्ण शिक्षा प्रदान करने के उद्देश्य से की गई थी।</p>
  </section>

  <section id="staff">
    <h2>स्टाफ</h2>
    <ul>
      <li>प्रधानाचार्य: श्री _________</li>
      <li>गणित शिक्षक: श्री _________</li>
      <li>विज्ञान शिक्षक: श्री _________</li>
    </ul>
  </section>

  <section id="students">
    <h2>विद्यार्थी कोना</h2>
    <p>प्रवेश, परिणाम और विभिन्न गतिविधियों की जानकारी यहाँ उपलब्ध होगी।</p>
  </section>

  <section id="gallery" class="gallery">
    <h2>गैलरी</h2>
    <img src="https://via.placeholder.com/200x150" alt="स्कूल फोटो 1">
    <img src="https://via.placeholder.com/200x150" alt="स्कूल फोटो 2">
    <img src="https://via.placeholder.com/200x150" alt="स्कूल फोटो 3">
  </section>

  <section id="notices">
    <h2>नोटिस बोर्ड</h2>
    <div class="notice-board">
      <marquee direction="up" scrollamount="2">
        <ul>
          <li>⚡ 10वीं और 12वीं बोर्ड परीक्षा का टाइम टेबल जारी।</li>
          <li>📢 प्रवेश प्रक्रिया 2025-26 के लिए आवेदन शुरू।</li>
          <li>🏆 वार्षिक खेलकूद प्रतियोगिता अगले माह आयोजित होगी।</li>
        </ul>
      </marquee>
    </div>
  </section>

  <section id="news">
    <h2>नवीनतम समाचार</h2>
    <div class="news">
      <marquee behavior="scroll" direction="left" scrollamount="4">
        📰 15 अगस्त: स्वतंत्रता दिवस विद्यालय में धूमधाम से मनाया गया। | 📰 05 सितम्बर: शिक्षक दिवस पर विशेष कार्यक्रम आयोजित।
      </marquee>
    </div>
  </section>

  <section id="admission">
    <h2>ऑनलाइन प्रवेश फॉर्म</h2>
    <form>
      <input type="text" placeholder="पूरा नाम" required>
      <input type="text" placeholder="पिता का नाम" required>
      <input type="number" placeholder="कक्षा" required>
      <input type="text" placeholder="पता" required>
      <button type="submit">फॉर्म सबमिट करें</button>
    </form>
  </section>

  <section id="result">
    <h2>रिज़ल्ट डाउनलोड</h2>
    <p><a href="#">📥 कक्षा 10वीं का रिज़ल्ट डाउनलोड करें</a></p>
    <p><a href="#">📥 कक्षा 12वीं का रिज़ल्ट डाउनलोड करें</a></p>
  </section>

  <section id="feedback">
    <h2>फीडबैक / सुझाव</h2>
    <form>
      <input type="text" placeholder="आपका नाम" required>
      <input type="email" placeholder="ईमेल" required>
      <textarea placeholder="अपना सुझाव लिखें" rows="5" required></textarea>
      <button type="submit">भेजें</button>
    </form>
  </section>

  <section id="contact">
    <h2>संपर्क करें</h2>
    <p>पता: राजकीय उच्च माध्यमिक विद्यालय, वडेरवास</p>
    <p>मोबाइल: +91-XXXXXXXXXX</p>
    <p>ईमेल: example@gmail.com</p>
  </section>

  <section id="admin">
    <h2>एडमिन लॉगिन</h2>
    <form>
      <input type="text" placeholder="यूज़रनेम" required>
      <input type="password" placeholder="पासवर्ड" required>
      <button type="submit">लॉगिन</button>
    </form>
  </section>

  <footer>
    <p>&copy; 2025 राजकीय उच्च माध्यमिक विद्यालय वडेरवास | सर्वाधिकार सुरक्षित</p>
  </footer>
</body>
</html>
