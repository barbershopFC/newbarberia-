[barberia.html](https://github.com/user-attachments/files/22102559/barberia.html)
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Control de cortes</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      padding: 40px;
      background: #f4f4f4;
    }
    h1 {
      color: #333;
    }
    #contador, #montoTotal {
      font-size: 40px;
      margin: 15px 0;
    }
    button {
      font-size: 18px;
      padding: 12px 25px;
      margin: 8px;
      cursor: pointer;
      border: none;
      border-radius: 8px;
    }
    .sumar {
      background: #28a745;
      color: white;
    }
    .reset {
      background: #dc3545;
      color: white;
    }
    #historial {
      margin-top: 30px;
      text-align: left;
      background: white;
      padding: 15px;
      border-radius: 8px;
      box-shadow: 0 0 5px rgba(0,0,0,0.1);
    }
    input {
      padding: 8px;
      font-size: 16px;
      margin-top: 10px;
      border-radius: 5px;
      border: 1px solid #ccc;
    }
  </style>
</head>
<body>
  <h1>💈 Control de cortes</h1>

  <p>Precio por corte:</p>
  <input type="number" id="precio" value="20000"> Gs

  <p>Hoy hiciste:</p>
  <div id="contador">0</div>
  <p>Total ganado hoy:</p>
  <div id="montoTotal">0 Gs</div>

  <button class="sumar" onclick="sumar()">+1 corte</button>
  <button class="reset" onclick="guardarDia()">Guardar día</button>

  <div id="historial">
    <h2>📅 Historial</h2>
    <ul id="listaHistorial"></ul>
  </div>

  <script>
    let contador = localStorage.getItem("cortes") ? parseInt(localStorage.getItem("cortes")) : 0;
    let precio = localStorage.getItem("precio") ? parseInt(localStorage.getItem("precio")) : 20000;
    document.getElementById("contador").textContent = contador;
    document.getElementById("precio").value = precio;
    actualizarMonto();

    // Función para sumar un corte
    function sumar() {
      contador++;
      localStorage.setItem("cortes", contador);
      document.getElementById("contador").textContent = contador;
      actualizarMonto();
    }

    // Actualiza el monto total
    function actualizarMonto() {
      let monto = contador * document.getElementById("precio").value;
      document.getElementById("montoTotal").textContent = monto + " Gs";
    }

    // Guarda el precio cuando cambia
    document.getElementById("precio").addEventListener("change", function() {
      precio = parseInt(this.value);
      localStorage.setItem("precio", precio);
      actualizarMonto();
    });

    // Guardar el día en el historial
    function guardarDia() {
      if (contador === 0) {
        alert("No hay cortes registrados hoy.");
        return;
      }
      let fecha = new Date().toLocaleDateString();
      let monto = contador * document.getElementById("precio").value;
      let registro = `${fecha}: ${contador} cortes - ${monto} Gs`;

      // Guardar en historial
      let historial = JSON.parse(localStorage.getItem("historial")) || [];
      historial.push(registro);
      localStorage.setItem("historial", JSON.stringify(historial));

      mostrarHistorial();

      // Reiniciar contador
      contador = 0;
      localStorage.setItem("cortes", contador);
      document.getElementById("contador").textContent = contador;
      actualizarMonto();
    }

    // Mostrar historial
    function mostrarHistorial() {
      let historial = JSON.parse(localStorage.getItem("historial")) || [];
      let lista = document.getElementById("listaHistorial");
      lista.innerHTML = "";
      historial.forEach(item => {
        let li = document.createElement("li");
        li.textContent = item;
        lista.appendChild(li);
      });
    }

    // Mostrar historial al cargar
    mostrarHistorial();
  </script>
</body>
</html>
