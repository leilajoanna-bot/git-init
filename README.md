<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bazar Online</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background: #f9f9f9;
    }

    header {
      background: #4CAF50;
      color: white;
      padding: 15px;
      text-align: center;
    }

    nav {
      background: #333;
      padding: 10px;
      text-align: center;
    }

    nav a {
      color: white;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
    }

    .container {
      padding: 20px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }

    .producto {
      background: white;
      border-radius: 8px;
      box-shadow: 0px 2px 6px rgba(0,0,0,0.1);
      padding: 15px;
      text-align: center;
    }

    .producto img {
      max-width: 100%;
      height: auto;
      border-radius: 5px;
    }

    .producto h3 {
      margin: 10px 0;
      font-size: 18px;
      color: #333;
    }

    .producto p {
      color: #777;
    }

    .producto button {
      background: #4CAF50;
      color: white;
      border: none;
      padding: 10px 15px;
      border-radius: 5px;
      cursor: pointer;
      margin-top: 10px;
    }

    .producto button:hover {
      background: #45a049;
    }

    footer {
      background: #333;
      color: white;
      text-align: center;
      padding: 15px;
      margin-top: 20px;
    }
  </style>
</head>
<body>

  <header>
    <h1>🛒 Bazar Online</h1>
    <p>Todo lo que necesitás para tu hogar en un solo lugar</p>
  </header>

  <nav>
    <a href="#">Inicio</a>
    <a href="#">Productos</a>
    <a href="#">Ofertas</a>
    <a href="#">Contacto</a>
  </nav>

  <section class="container">
    <div class="producto">
      <img src="https://via.placeholder.com/200" alt="Producto 1">
      <h3>Taza de Cerámica</h3>
      <p>$1200</p>
      <button>Agregar al carrito</button>
    </div>

    <div class="producto">
      <img src="https://via.placeholder.com/200" alt="Producto 2">
      <h3>Juego de Cubiertos</h3>
      <p>$3500</p>
      <button>Agregar al carrito</button>
    </div>

    <div class="producto">
      <img src="https://via.placeholder.com/200" alt="Producto 3">
      <h3>Tabla de Madera</h3>
      <p>$2500</p>
      <button>Agregar al carrito</button>
    </div>

    <div class="producto">
      <img src="https://via.placeholder.com/200" alt="Producto 4">
      <h3>Florero Decorativo</h3>
      <p>$2800</p>
      <button>Agregar al carrito</button>
    </div>
  </section>

  <footer>
    <p>© 2025 Bazar Online - Todos los derechos reservados</p>
  </footer>

</body>
</html>
