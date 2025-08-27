<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Noticia de Última Hora</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      padding: 20px;
      background-color: #f4f4f4;
    }
    .noticia {
      background-color: white;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }
    .ubicacion {
      margin-top: 20px;
      padding: 15px;
      background-color: #e0f7fa;
      border-radius: 8px;
    }
  </style>
</head>
<body>

  <div class="noticia">
    <h2>🌎 Terremoto leve sacude el norte de México</h2>
    <p>El Servicio Sismológico Nacional reportó un sismo de magnitud 4.2 cerca de Monterrey. No se han registrado daños, pero se recomienda estar atentos a réplicas.</p>
    <p><strong>Fuente:</strong> Simulación para proyecto académico</p>
  </div>

  <div class="ubicacion" id="ubicacion">
    <h3>📍 Verificando tu ubicación...</h3>
    <p id="output">Esperando permiso del navegador...</p>
  </div>

  <script>
    window.onload = function() {
      if (navigator.geolocation) {
        navigator.geolocation.getCurrentPosition(showPosition, showError);
      } else {
        document.getElementById("output").innerText = "Tu navegador no soporta geolocalización.";
      }
    }

    function showPosition(position) {
      const lat = position.coords.latitude.toFixed(5);
      const lon = position.coords.longitude.toFixed(5);
      document.getElementById("output").innerText = `Tu ubicación aproximada es:\nLatitud: ${lat}, Longitud: ${lon}`;
    }

    function showError(error) {
      switch(error.code) {
        case error.PERMISSION_DENIED:
          document.getElementById("output").innerText = "No se otorgó permiso para acceder a la ubicación.";
          break;
        case error.POSITION_UNAVAILABLE:
          document.getElementById("output").innerText = "La información de ubicación no está disponible.";
          break;
        case error.TIMEOUT:
          document.getElementById("output").innerText = "La solicitud de ubicación expiró.";
          break;
        default:
          document.getElementById("output").innerText = "Ocurrió un error desconocido.";
      }
    }
  </script>

</body>
</html>
