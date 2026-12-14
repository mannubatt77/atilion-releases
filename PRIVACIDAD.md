# Política de privacidad de Atilion

*Última actualización: 9 de diciembre de 2026 · batsistemas*

Atilion es una barra de tareas para Windows. **No tiene cuentas, no tiene publicidad y no envía datos a
batsistemas.** No hay analíticas ni telemetría. Todo lo que Atilion guarda queda en tu PC.

## Qué guarda en tu PC

- **Ajustes y perfiles** (posición, tema, widgets prendidos, apps ancladas, ciudad del clima, direcciones de
  tus calendarios y los tokens de Home Assistant y GitHub si los cargás, cifrados), en `settings.json` y
  `perfiles.json` dentro de la carpeta de datos de Atilion. Ahí también quedan el equipo de fútbol elegido,
  las últimas cotizaciones del dólar y el historial de pruebas de velocidad.
- **Tus notas y tareas** (widget de notas), en `notas.json` en la misma carpeta.
- **Un registro de errores** (`log.txt`) para diagnosticar problemas. No incluye contraseñas, tokens ni
  direcciones de calendario.
- **El historial del portapapeles** vive solo en memoria y se borra al cerrar Atilion.

## Qué lee de tu PC (sin enviarlo a ningún lado)

Solo para mostrarlo en la barra:

- Uso del procesador, memoria, disco, red, batería, temperaturas, volumen y brillo.
- Las ventanas y apps abiertas, y los íconos de la bandeja del sistema.
- Tus notificaciones de Windows, para el contador y el panel de notificaciones.
- Tu carpeta de Descargas, para mostrar las últimas descargas en el panel Archivos.
- La biblioteca de Steam, si tenés Steam instalado.
- Los registros locales de **Claude Code** (`~/.claude`) y de **Codex CLI** (`~/.codex`), para mostrar el uso de
  tokens y de los límites del plan.
- Los dispositivos Bluetooth conectados, para mostrar su batería.
- Tu ubicación de Windows, **solo si la permitís**, para el clima. Si no la permitís, se usa la ciudad que elijas.
- Las lecturas de programas de sensores que tengas abiertos (MSI Afterburner, RivaTuner, HWiNFO, Core Temp,
  AIDA64, LibreHardwareMonitor), para temperaturas y cuadros por segundo.
- El texto que tengas seleccionado, **solo cuando apretás el atajo del traductor** (lo copia al portapapeles).
- Si activás «La tecla Windows abre el buscador de Atilion», Atilion escucha el teclado **solo para saber si
  apretaste la tecla Windows sola**. No mira qué escribís, no guarda nada y no envía nada.

## A qué servicios se conecta

Atilion consulta estos servicios directamente desde tu PC. Cada uno recibe tu dirección IP, como cualquier
página web, y lo que se indica:

| Servicio | Para qué | Qué recibe |
|---|---|---|
| Open-Meteo (`api.open-meteo.com`, `geocoding-api.open-meteo.com`) | Clima y búsqueda de ciudades | Coordenadas aproximadas o el nombre de la ciudad |
| Alertas meteorológicas: SMN (`ssl.smn.gob.ar`), NWS (`api.weather.gov`), MeteoAlarm (`feeds.meteoalarm.org`) | Alertas oficiales en Argentina, EE. UU. y Europa (se puede apagar) | SMN: nada (el feed es el mismo para todos; la zona se calcula en tu PC). NWS: coordenadas redondeadas (~1 km). MeteoAlarm: solo el país |
| DolarApi (`dolarapi.com`) y ExchangeRate-API (`open.er-api.com`) | Cotizaciones en el buscador | Las monedas consultadas |
| ipify (`api.ipify.org`) | Mostrar tu IP pública cuando la pedís | Nada más que la consulta |
| DolarApi (`dolarapi.com`) | Widget del dólar | Nada más que la consulta |
| Argentina Datos (`api.argentinadatos.com`) | Feriados del calendario | El año consultado |
| ESPN (`site.api.espn.com`) | Widget de fútbol | Las ligas y fechas consultadas (no el equipo que seguís) |
| Páginas de estado de Anthropic, OpenAI, GitHub, Discord y Cloudflare | Widget de estado de servicios | Nada más que la consulta |
| MyMemory (`api.mymemory.translated.net`) | Traductor (`tr …` o el atajo) | **El texto que pedís traducir** |
| Cloudflare (`speed.cloudflare.com`) | Prueba de velocidad, solo cuando tocás «Medir» | Datos de prueba sin contenido |
| GitHub (`api.github.com`) | Widget de GitHub, solo si cargás tu token | Tu token personal; Atilion solo lee tus pull requests, la CI y los avisos |
| Playnite (archivo local, sin red) | Widget de juegos de Playnite, solo si instalás la extensión | Nada: la extensión deja la lista en tu PC y Atilion la lee; tocar un juego abre `playnite://` |
| Tus calendarios (Google, Outlook u otros) | Próxima reunión | La dirección privada iCal que cargaste |
| Tu Home Assistant | Control de la casa | Tu token, solo hacia tu propio servidor |

Al tocar un widget o un resultado del buscador, Atilion puede abrir páginas en tu navegador (por ejemplo
claude.ai, chatgpt.com o una búsqueda de Google). Lo que pase ahí se rige por la política de cada sitio.

## Tus datos, tu control

- Podés apagar cualquier widget desde el menú (clic derecho sobre la barra → **Widgets**).
- Al desinstalar Atilion desde la Microsoft Store se borran sus datos.
- Atilion no está dirigida a menores de 13 años y no recopila datos personales de nadie.

## Contacto

Consultas sobre privacidad: batsistemas — [mbattoia.cnsc@gmail.com](mailto:mbattoia.cnsc@gmail.com)
