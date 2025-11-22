# Kn.silva<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Auxílio KN</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #0d1b3d;
      color: #ffffff;
      margin: 0;
      padding: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    .container {
      background: #132b63;
      padding: 30px;
      border-radius: 15px;
      width: 90%;
      max-width: 400px;
      box-shadow: 0px 0px 15px rgba(0,0,0,0.4);
      text-align: center;
    }
    input {
      width: 100%;
      padding: 10px;
      border-radius: 8px;
      border: none;
      margin-top: 10px;
      font-size: 16px;
    }
    button {
      width: 100%;
      padding: 12px;
      margin-top: 15px;
      font-size: 17px;
      background: #0a58ca;
      border: none;
      color: white;
      border-radius: 10px;
      cursor: pointer;
      opacity: 0.6;
      transition: 0.2s;
    }
    button.active {
      opacity: 1;
      background: #1f7cff;
      transform: scale(1.05);
      box-shadow: 0px 0px 10px #1f7cff;
    }
    #painelAuxilio {
      display: none;
    }
  </style>
</head>
<body>
  <div class="container" id="telaKey">
    <h2>🔐 Tela de Key – Auxílio KN</h2>
    <p>Digite a Key correta para acessar:</p>
    <input type="text" id="keyInput" placeholder="Digite a Key...">
    <button onclick="verificarKey()">Entrar</button>
  </div>

  <div class="container" id="painelAuxilio">
    <h2>Auxílio KN</h2>
    <button id="btnAtivar" onclick="toggleBotao(this)">Ativar</button>
    <button id="btnDesativar" onclick="toggleBotao(this)">Desativar</button>
    <button id="btnInjetar" onclick="injetar()">Injetar</button>
  </div>

  <script>
    const keyCorreta = "knsensi01";

    function verificarKey() {
      const value = document.getElementById("keyInput").value;
      if (value === keyCorreta) {
        document.getElementById("telaKey").style.display = "none";
        document.getElementById("painelAuxilio").style.display = "block";
      } else {
        alert("Key incorreta!");
      }
    }

    function toggleBotao(btn) {
      btn.classList.toggle("active");
    }

    function injetar() {
      alert("Injetando... Abrindo Free Fire!");
      // Aqui abrir Free Fire real não é possível, mas simula.
    }
  </script>
</body>
</html>
