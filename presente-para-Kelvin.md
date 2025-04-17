
<!DOCTYPE html><html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Para o Kelvin</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: #111;
      color: #fff;
      text-align: center;
    }
    .container {
      padding: 30px 20px;
    }
    .mensagem {
      font-size: 1.5rem;
      margin-bottom: 40px;
      max-width: 700px;
      margin-left: auto;
      margin-right: auto;
    }
    .galeria {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 15px;
    }
    .galeria img {
      width: 250px;
      height: auto;
      border-radius: 20px;
      box-shadow: 0 0 15px rgba(255, 255, 255, 0.2);
    }
    audio {
      margin-top: 30px;
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="mensagem">
      <p>
        “Essa música fala muito sobre o que ainda mora aqui dentro. Espero que,
        ao ouvir, você sinta um pouco da verdade que existe no meu coração.”
      </p>
    </div><audio controls autoplay loop>
  <source src="musica.mp3" type="audio/mpeg" />
  Seu navegador não suporta áudio.
</audio>

<div class="galeria">
  <img src="foto1.jpg" alt="Foto do casal" />
  <img src="foto2.jpg" alt="Foto do casal" />
  <img src="foto3.jpg" alt="Foto do casal" />
  <img src="foto4.jpg" alt="Foto do casal" />
  <img src="foto5.jpg" alt="Foto do casal" />
  <img src="foto6.jpg" alt="Foto do casal" />
</div>

  </div>
</body>
</html>