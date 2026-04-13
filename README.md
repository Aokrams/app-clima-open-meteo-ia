# 🌤️ App Clima con Open-Meteo

Aplicación web simple que permite consultar el clima de una ciudad utilizando la API de **Open-Meteo**.

Está pensada para desarrolladores junior que quieran entender cómo consumir APIs, trabajar con JavaScript y mostrar datos en pantalla.

---

## 🚀 ¿Qué hace este proyecto?

Esta aplicación:

1. Recibe el nombre de una ciudad (ej: Santiago)
2. Consulta la API de geolocalización de Open-Meteo para obtener:
   - Latitud
   - Longitud
3. Usa esas coordenadas para consultar el clima
4. Muestra:
   - Pronóstico de 5 días
   - Temperatura mínima y máxima
   - Estado del clima (soleado, lluvia, etc.)
   - Viento y precipitaciones

---

## 🧠 ¿Cómo funciona?

El flujo es el siguiente:
Ciudad → Geocoding API → Coordenadas → Weather API → Datos del clima → UI

### Paso a paso:

1. El usuario escribe una ciudad
2. Se llama a: https://geocoding-api.open-meteo.com/v1/search
3. Se obtienen coordenadas (`latitude`, `longitude`)
4. Luego se llama a: https://api.open-meteo.com/v1/forecast
5. Se procesan los datos
6. Se renderiza el resultado en pantalla

---

## 📁 Estructura del proyecto
/proyecto
│
├── index.html # Contiene HTML, CSS y JavaScript
└── README.md # Documentación


---

## 🧩 Funciones principales

### 🔹 `obtenerPronosticoCincoDias(ciudad)`

Función principal que:

- Valida la entrada
- Llama a la API de geocoding
- Llama a la API de clima
- Procesa los datos
- Retorna un objeto con el pronóstico

---

### 🔹 `traducirCodigoClima(code)`

Convierte códigos numéricos de la API en texto:

```js
0 → "Despejado"
61 → "Lluvia ligera"
95 → "Tormenta eléctrica"

### 🔹 `renderizarPronostico(data)`

Se encarga de mostrar los datos en la interfaz HTML.

### 🔹 `buscarPronostico()`

Función que se ejecuta cuando el usuario hace clic en el botón o presiona Enter.

📦 Ejemplo de uso
🔸 Desde la interfaz
Abre el archivo index.html

Escribe una ciudad:

Santiago
Presiona "Buscar"
Verás el pronóstico en pantalla