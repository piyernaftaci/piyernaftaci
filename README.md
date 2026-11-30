## Hi there 👋

<!--
**piyernaftaci/piyernaftaci** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Token Test Paneli</title>
  <style>
    * { box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body {
      margin: 0; padding: 20px; min-height: 100vh;
      background: #0d0f12; color: #f1f5f9;
      display: flex; align-items: center; justify-content: center;
    }
    .card {
      width: 100%; max-width: 420px; background: #161a20;
      border: 1px solid #262c36; border-radius: 16px; padding: 24px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.5);
    }
    .badge {
      display: inline-block; background: rgba(240, 185, 11, 0.15);
      color: #f0b90b; font-size: 11px; font-weight: 700;
      padding: 4px 10px; border-radius: 20px; margin-bottom: 12px;
    }
    .top-center { text-align: center; }
    .logo-wrap { display: flex; justify-content: center; margin-bottom: 12px; }
    .token-logo {
      width: 76px; height: 76px; border-radius: 50%; object-fit: cover;
      border: 2px solid #f0b90b; background: #0d0f12;
      display: flex; align-items: center; justify-content: center;
      font-size: 26px; font-weight: 700; color: #f0b90b;
    }
    h1 { margin: 0 0 4px; font-size: 21px; text-align: center; }
    .owner-tag {
      text-align: center; color: #f0b90b; font-size: 13px;
      font-weight: 500; margin-bottom: 6px;
    }
    .sub {
      text-align: center; color: #94a3b8; font-size: 12px;
      margin-bottom: 18px; word-break: break-all;
    }
    .box {
      background: #0d0f12; border: 1px solid #262c36; border-radius: 12px;
      padding: 14px; margin-bottom: 16px; font-size: 14px;
    }
    .row { display: flex; justify-content: space-between; margin-bottom: 8px; }
    .row:last-child { margin-bottom: 0; }
    .label { color: #94a3b8; }
    .val { font-weight: 600; }
    input {
      width: 100%; padding: 12px; margin-bottom: 12px;
      background: #0d0f12; border: 1px solid #262c36; border-radius: 10px;
      color: #fff; font-size: 14px; outline: none;
    }
    input:focus { border-color: #f0b90b; }
    button {
      width: 100%; padding: 13px; border: none; border-radius: 10px;
      font-size: 15px; font-weight: 600; cursor: pointer; margin-bottom: 10px;
      transition: opacity 0.2s;
    }
    button:active { opacity: 0.8; }
    .btn-primary { background: #f0b90b; color: #000; }
    .btn-claim { background: #10b981; color: #000; }
    .btn-reset { background: transparent; border: 1px solid #262c36; color: #94a3b8; font-size: 12px; padding: 8px; }
    .status {
      margin-top: 10px; font-size: 13px; text-align: center;
      color: #10b981; word-break: break-word; min-height: 18px;
    }
    .history {
      margin-top: 16px; border-top: 1px solid #262c36; padding-top: 12px;
      font-size: 12px; color: #94a3b8;
    }
    .tx-item {
      background: #0d0f12; border: 1px solid #262c36; border-radius: 8px;
      padding: 8px 10px; margin-top: 6px; display: flex; justify-content: space-between;
    }
  </style>
</head>
<body>

<div class="card">
  <div class="top-center">
    <span class="badge">TEST / SİMÜLASYON MODU</span>
  </div>

  <!-- Logo Alanı -->
  <div class="logo-wrap" id="logoContainer"></div>

  <!-- Token ve Sahip Bilgileri -->
  <h1 id="tokenTitle"></h1>
  <div class="owner-tag" id="ownerDisplay"></div>
  <div class="sub" id="contractDisplay"></div>

  <!-- Bakiye ve Arz Kutusu -->
  <div class="box">
    <div class="row">
      <span class="label">Toplam Arz:</span>
      <span class="val" id="totalSupplyDisplay"></span>
    </div>
    <div class="row">
      <span class="label">Cüzdan Bakiyen:</span>
      <span class="val" id="userBalanceDisplay" style="color: #f0b90b;"></span>
    </div>
    <div class="row">
      <span class="label">Test Cüzdan No:</span>
      <span class="val" id="mockWalletDisplay"></span>
    </div>
  </div>

  <!-- Transfer Formu -->
  <input type="text" id="toAddress" placeholder="Alıcı Adresi veya İsim (Örn: 0x71C... veya Ahmet)" />
  <input type="number" id="sendAmount" placeholder="Gönderilecek Miktar" step="any" />
  <button class="btn-primary" onclick="sendTestTokens()">Token Gönder</button>

  <!-- Ücretsiz Test Talep Butonu -->
  <button class="btn-claim" onclick="claimTestTokens()">+ 100 Test Token Talep Et</button>

  <div class="status" id="statusText"></div>

  <!-- Son İşlemler Listesi -->
  <div class="history" id="historySection">
    <div><strong>Son İşlemler:</strong></div>
    <div id="txList"></div>
  </div>

  <button class="btn-reset" style="margin-top: 14px;" onclick="resetDemo()">Bakiyeyi Sıfırla</button>
</div>

<script>
  // =========================================================
  // 1. KENDİ TEST BİLGİLERİNİ BURADAN DÜZENLE
  // =========================================================
  const TOKEN_NAME        = "İbrahim Kazcı Token";
  const TOKEN_SYMBOL      = "IKT";
  const OWNER_FULL_NAME   = "İbrahim Kazcı";
  const TOTAL_SUPPLY      = 1000000;     // Toplam token miktarı
  const INITIAL_BALANCE   = 5000;        // Sayfa ilk açıldığında görünen başlangıç bakiyesi
  const TOKEN_LOGO_URL    = "";          // GitHub'a logo.png yüklersen "./logo.png" yaz, boş bırakırsan baş harf çıkar
  const FAKE_CONTRACT     = "0x9A4F82...TEST7E1B"; // Ekranda görünecek temsili kod
  // =========================================================

  const STORAGE_KEY = "sim_token_balance_v1";
  const TX_KEY      = "sim_token_tx_v1";

  let currentBalance = Number(localStorage.getItem(STORAGE_KEY));
  if (isNaN(currentBalance) || localStorage.getItem(STORAGE_KEY) === null) {
    currentBalance = INITIAL_BALANCE;
    localStorage.setItem(STORAGE_KEY, currentBalance);
  }

  let transactions = JSON.parse(localStorage.getItem(TX_KEY) || "[]");

  // Logo yükleme (Resim yoksa sembolün ilk harfini şık bir rozet yapar)
  const logoContainer = document.getElementById("logoContainer");
  if (TOKEN_LOGO_URL) {
    logoContainer.innerHTML = `<img class="token-logo" src="${TOKEN_LOGO_URL}" alt="${TOKEN_SYMBOL}" />`;
  } else {
    logoContainer.innerHTML = `<div class="token-logo">${TOKEN_SYMBOL.charAt(0)}</div>`;
  }

  // Sabit metinleri yerleştir
  document.title = `${TOKEN_NAME} (${TOKEN_SYMBOL})`;
  document.getElementById("tokenTitle").innerText = `${TOKEN_NAME} (${TOKEN_SYMBOL})`;
  document.getElementById("ownerDisplay").innerText = `Kurucu / Sahip: ${OWNER_FULL_NAME}`;
  document.getElementById("contractDisplay").innerText = `Referans Kodu: ${FAKE_CONTRACT}`;
  document.getElementById("totalSupplyDisplay").innerText = `${TOTAL_SUPPLY.toLocaleString("tr-TR")} ${TOKEN_SYMBOL}`;
  document.getElementById("mockWalletDisplay").innerText = "0x3F82...91C4 (Demo)";

  function renderUI() {
    document.getElementById("userBalanceDisplay").innerText =
      `${currentBalance.toLocaleString("tr-TR")} ${TOKEN_SYMBOL}`;

    const txList = document.getElementById("txList");
    if (transactions.length === 0) {
      txList.innerHTML = `<div style="margin-top:6px; color:#64748b;">Henüz işlem yapılmadı.</div>`;
      return;
    }

    txList.innerHTML = transactions.slice(0, 5).map(tx => `
      <div class="tx-item">
        <span>${tx.type}: <strong>${tx.target}</strong></span>
        <span style="color:${tx.color}; font-weight:600;">${tx.sign}${tx.amount} ${TOKEN_SYMBOL}</span>
      </div>
    `).join("");
  }

  function showStatus(msg, isError = false) {
    const el = document.getElementById("statusText");
    el.style.color = isError ? "#ef4444" : "#10b981";
    el.innerText = msg;
  }

  function sendTestTokens() {
    const to = document.getElementById("toAddress").value.trim();
    const amount = Number(document.getElementById("sendAmount").value);

    if (!to) {
      showStatus("Lütfen bir alıcı adı veya adresi girin.", true);
      return;
    }
    if (!amount || amount <= 0) {
      showStatus("Geçerli bir miktar girin.", true);
      return;
    }
    if (amount > currentBalance) {
      showStatus("Yetersiz test bakiyesi!", true);
      return;
    }

    currentBalance -= amount;
    localStorage.setItem(STORAGE_KEY, currentBalance);

    transactions.unshift({
      type: "Gönderildi",
      target: to.length > 14 ? to.slice(0, 6) + "..." + to.slice(-4) : to,
      amount: amount.toLocaleString("tr-TR"),
      sign: "-",
      color: "#f87171"
    });
    localStorage.setItem(TX_KEY, JSON.stringify(transactions));

    document.getElementById("sendAmount").value = "";
    renderUI();
    showStatus(`${amount.toLocaleString("tr-TR")} ${TOKEN_SYMBOL} başarıyla gönderildi.`);
  }

  function claimTestTokens() {
    const bonus = 100;
    currentBalance += bonus;
    localStorage.setItem(STORAGE_KEY, currentBalance);

    transactions.unshift({
      type: "Talep (Claim)",
      target: "Sistem",
      amount: bonus.toLocaleString("tr-TR"),
      sign: "+",
      color: "#10b981"
    });
    localStorage.setItem(TX_KEY, JSON.stringify(transactions));

    renderUI();
    showStatus(`+${bonus} ${TOKEN_SYMBOL} test bakiyene eklendi.`);
  }

  function resetDemo() {
    currentBalance = INITIAL_BALANCE;
    transactions = [];
    localStorage.setItem(STORAGE_KEY, currentBalance);
    localStorage.setItem(TX_KEY, "[]");
    renderUI();
    showStatus("Test bakiyesi başlangıç durumuna sıfırlandı.");
  }

  renderUI();
</script>

</body>
</html>
