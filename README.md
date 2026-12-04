Magellan 9800i Control Tool
Herramienta web para reiniciar y enviar comandos al escáner Datalogic Magellan 9800i a través del puerto Host (USB-COM / RS-232) usando la Web Serial API.

Características
Configuración de puerto serie antes de abrir:
Baud Rate
Data Bits (Data Size)
Parity
Stop Bits
Comandos rápidos: Reset (R), Enable (E), Disable (D), Beep (B), Identificación (i), Health (h), Status (s)
Envío de comandos personalizados
Consola de envío/recepción en tiempo real
Requisitos
Navegador Chrome o Edge
Página servida por HTTPS (o localhost)
Escáner en modo USB-COM o RS-232
Driver USB-COM de Datalogic instalado (si usas USB)
Valores típicos recomendados
Parámetro	Valor recomendado
Baud Rate	9600
Data Bits	8
Parity	None
Stop Bits	1
Cómo publicar en GitHub Pages
Crea un repositorio en GitHub (ejemplo: magellan-reset).
Sube los archivos index.html y este README.md.
Ve a Settings → Pages.
En Source selecciona la rama main (o master) y la carpeta / (root).
Guarda. En 1-2 minutos tendrás una URL tipo:
https://TU_USUARIO.github.io/magellan-reset/
Uso
Abre la URL en Chrome o Edge.
Configura Baud / Data Bits / Parity / Stop Bits.
Pulsa Conectar puerto y selecciona el COM del Magellan.
Usa el botón REINICIAR ESCÁNER o los demás comandos.
Nota
La Web Serial API solo funciona en contextos seguros (https:// o localhost). No funciona en http:// normal.
