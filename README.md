# halalstock
halol sksiyalarni aniqlash sayti
<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Halol Aksiyalar AI Tekshiruvi</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <div class="container">
    <h2>📊 Halol Aksiyalar AI Tahlili</h2>
    <input id="ticker" placeholder="Masalan: URTS" />
    <button onclick="check()">Tekshirish</button>
    <div id="result" class="result"></div>
  </div>

  <script>
    async function check() {
      const ticker = document.getElementById("ticker").value.trim();
      if (!ticker) return alert("Ticker kiriting!");

      const res = await fetch("http://127.0.0.1:8000/analyze", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ ticker })
      });
      const data = await res.json();

      document.getElementById("result").innerHTML = `
        <h3>${data.company_name}</h3>
        <p>Foizli daromad: ${data.profit_from_interest}%</p>
        <p>Qarz ulushi: ${data.debt_ratio}%</p>
        <p>Harom faoliyat: ${data.harom_activity}%</p>
        <h3>Natija: ${data.verdict}</h3>
      `;
    }
  </script>
</body>
</html>
