<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>تصويت شورت</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      background-color: #fff; /* خلفية بيضاء */
      color: #000; /* نص أسود */
    }
    h1 {
      color: #d4af37; /* ذهبي */
      margin-top: 20px;
      text-shadow: 1px 1px 2px #000; /* لمسة أسود للتميز */
    }
    .cards-container {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 20px;
      margin-top: 30px;
    }
    .card {
      background-color: #000; /* أسود */
      border: 2px solid #d4af37; /* إطار ذهبي */
      border-radius: 15px;
      padding: 15px;
      width: 200px;
      text-align: center;
      box-shadow: 0 4px 10px rgba(0,0,0,0.3);
      color: #fff; /* نص أبيض داخل البطاقة */
    }
    .card img {
      width: 150px;
      height: 150px;
      object-fit: cover;
      border-radius: 10px;
      border: 2px solid #d4af37; /* إطار ذهبي للصورة */
    }
    .card button {
      margin-top: 10px;
      padding: 8px 12px;
      font-size: 16px;
      border: none;
      border-radius: 5px;
      background-color: #d4af37; /* ذهبي */
      color: #000; /* نص أسود على الزر */
      cursor: pointer;
      font-weight: bold;
    }
    .card button:hover {
      background-color: #ffd700; /* ذهبي فاتح عند المرور */
    }
    #voteMessage {
      margin-top: 20px; 
      font-weight: bold; 
      color: #d4af37; /* رسالة التصويت بالذهبي */
      text-shadow: 1px 1px 2px #000;
    }
  </style>
</head>
<body>

  <h1>من الأفضل في فيديوهات شورت</h1>

  <div class="cards-container">
    <div class="card">
      <img src="images/iyad.jpg" alt="Iyad star💫">
      <h2>Iyad star💫</h2>
      <button onclick="vote('Iyad star💫')">تصويت</button>
    </div>

    <div class="card">
      <img src="images/hana.jpg" alt="💓 Hana">
      <h2>💓 Hana</h2>
      <button onclick="vote('💓 Hana')">تصويت</button>
    </div>

    <div class="card">
      <img src="images/lina.jpg" alt="Lina🌹">
      <h2>Lina🌹</h2>
      <button onclick="vote('Lina🌹')">تصويت</button>
    </div>

    <div class="card">
      <img src="images/bint.jpg" alt="Doaadz🐢">
      <h2>Doaadz🐢</h2>
      <button onclick="vote('Doaadz🐢')">تصويت</button>
    </div>
  </div>

  <p id="voteMessage"></p>

  <script>
    function vote(name) {
      document.getElementById("voteMessage").innerText = "تم التصويت لـ: " + name;
    }
  </script>

</body>
</html># Pazuwards-
