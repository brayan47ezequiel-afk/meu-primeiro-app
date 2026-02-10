<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>LuxApp</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      background-color: black;
      color: white;
      font-family: Arial;
      text-align: center;
    }

    img {
      width: 90%;
      margin-top: 20px;
      border-radius: 15px;
    }

    button {
      padding: 15px;
      margin-top: 20px;
      font-size: 18px;
      background-color: gold;
      border: none;
      border-radius: 10px;
    }
  </style>
</head>

<body>

<h1>LuxApp</h1>

<p>Fotos luxuosas realistas</p>

<img src="https://picsum.photos/400/600">

<br>

<button onclick="novaFoto()">Nova Foto</button>

<script>
function novaFoto() {
  document.querySelector("img").src =
  "https://picsum.photos/400/600?random=" + Math.random();
}
</script>

</body>
</html>
