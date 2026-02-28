<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>vizao matheus</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background-color: #111;
      color: white;
      text-align: center;
    }

    header {
      background-color: #8B0000;
      padding: 20px;
      font-size: 28px;
      font-weight: bold;
      text-transform: uppercase;
      letter-spacing: 2px;
    }

    .container {
      padding: 40px;
    }

    .card {
      background-color: #1a1a1a;
      border: 2px solid red;
      border-radius: 10px;
      padding: 20px;
      margin: 20px auto;
      max-width: 400px;
      box-shadow: 0 0 10px red;
    }

    button {
      background-color: red;
      border: none;
      padding: 10px 20px;
      color: white;
      font-size: 16px;
      border-radius: 5px;
      cursor: pointer;
    }

    button:hover {
      background-color: darkred;
    }
  </style>
</head>
<body>

  <header>
    vizao matheus
  </header>

  <div class="container">
    <div class="card">
      <h2>Bem-vindo</h2>
      <p>Esse é um site simples com estilo vermelho 🔴</p>
      <button onclick="alert('Salve, Matheus!')">Clique aqui</button>
    </div>

    <div class="card">
      <h2>Detalhes</h2>
      <p>Layout básico com tema escuro e destaques em vermelho.</p>
    </div>
  </div>

</body>
</html>
