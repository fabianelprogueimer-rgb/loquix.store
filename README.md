<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Tienda Online</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f5f5f5;
      color: #333;
    }
    header {
      background: #111;
      color: white;
      padding: 20px;
      text-align: center;
    }
    section {
      padding: 40px 20px;
      max-width: 1000px;
      margin: auto;
    }
    .producto {
      background: white;
      border-radius: 10px;
      padding: 20px;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 20px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }
    .producto img {
      width: 100%;
      border-radius: 10px;
    }
    .precio {
      font-size: 28px;
      color: #e63946;
      margin: 10px 0;
    }
    .boton {
      display: inline-block;
      background: #25d366;
      color: white;
      padding: 15px 25px;
      text-decoration: none;
      font-size: 18px;
      border-radius: 5px;
      margin-top: 15px;
    }
    .boton:hover {
      background: #1ebc59;
    }
    footer {
      text-align: center;
      padding: 20px;
      background: #111;
      color: white;
      margin-top: 40px;
    }
    @media (max-width: 768px) {
      .producto {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>

<header>
  <h1>Mi Tienda Online</h1>
  <p>Producto de alta calidad – Envíos rápidos</p>
</header>

<section>
  <div class="producto">
    <img src="https://via.placeholder.com/500" alt="Producto">
    <div>
      <h2>Nombre del Producto</h2>
      <p>
        Aquí va la descripción de tu producto. Explica beneficios,
        para qué sirve y por qué deberían comprarlo.
      </p>
      <div class="precio">$49.99</div>
      <a class="boton" href="https://wa.me/5210000000000?text=Hola,%20quiero%20comprar%20el%20producto" target="_blank">
        Comprar por WhatsApp
      </a>
    </div>
  </div>
</section>

<footer>
  <p>© 2026 - Mi Tienda | Todos los derechos reservados</p>
</footer>

</body>
</html>
