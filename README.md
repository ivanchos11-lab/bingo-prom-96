# Bingo Prom 96 · sitio en vivo

Pantalla y páginas del jugador (Vercel). Las balotas llegan al instante por Firebase;
el panel del cantador, las ventas y los PDF siguen en Google Apps Script.

- `config.js`: lo único que se edita (URL /exec de Apps Script y URL de Firebase).
- `index.html`: enrutador de enlaces cortos (`?p`, `?20-abc123`, `?v=admin`).
- `pantalla.html`, `jugador.html`, `carton.html`, `verificar.html`, `pdf.html`: páginas generadas.
conectado a vercel
