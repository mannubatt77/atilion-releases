# Historial de cambios

Todas las versiones de Atilion (antes **Franja**). Formato: lo nuevo primero.
Las versiones se publican en [atilion-releases](https://github.com/mannubatt77/atilion-releases).

## 1.19.3 — 2026-12-29

### Arreglos
- **El widget de Playnite podía mostrar un solo juego.** Ahora muestra toda la biblioteca: primero los instalados y después los que no (hasta 120). Tocar uno sin instalar abre su ficha en Playnite.
- Si la extensión de Playnite es de una versión anterior, el widget lo avisa y trae el botón «Actualizar extensión».
- Los juegos sin carátula ni fondo muestran su ícono, y volvieron los íconos de «Jugar» y «Abrir Playnite».

### Extensión de Playnite 1.2
- Pasa toda la biblioteca. Se actualiza aparte: descargá AtilionPlaynite.pext, abrilo y reiniciá Playnite.

## 1.19.2 — 2026-12-29

### Novedades
- **Widget de Playnite con el diseño del de Steam**: el último juego en grande con su fondo y el botón «Jugar», y abajo la grilla de carátulas de tus juegos instalados.
- **Extensión de Atilion para Playnite 1.1** ([AtilionPlaynite.pext](https://github.com/mannubatt77/atilion-releases/raw/main/AtilionPlaynite.pext)): ahora pasa también los juegos instalados y la imagen de fondo. Para actualizarla, abrí el archivo nuevo con Playnite abierto y reinicialo.

## 1.19.1 — 2026-12-17

### Arreglos
- **La barra quedaba corrida hacia arriba después de una captura de pantalla** (había que apagar y prender «Flotante»). Ahora vuelve sola a su lugar.

## 1.19.0 — 2026-12-17

### Novedades
- **Widgets distintos en cada pantalla:** en «Monitor donde va la barra → Widgets en cada pantalla» elegís qué widgets van en la barra de cada otra pantalla (junto al reloj). Si esa pantalla se desconecta, vuelven solos a la barra principal. Sin elegir nada, todo queda como antes.

### Arreglos
- **Epic Games decía «no instalado»** cuando el launcher estaba en otra carpeta o disco. Ahora lo encuentra por el enlace de Epic que registra Windows, por Aplicaciones instaladas y por la lista de juegos del launcher.

## 1.18.6 — 2026-12-17

### Mejoras
- **Diagnóstico de consumo más completo:** ahora también dice qué animaciones están corriendo, qué hilos están más ocupados y qué estilos tenés elegidos, para encontrar lo que más gasta sin tocar nada a ciegas.

## 1.18.5 — 2026-12-16

### Mejoras
- **Diagnóstico de consumo:** en el menú de la barra, «Copiar diagnóstico de consumo» copia qué parte de Atilion usó más CPU en el último minuto (cada widget por separado, y el dibujo y las tareas de fondo). No se guarda ni se envía nada.
- **Menos redibujos:** el latido de lo que está en curso, el punto de la isla en un partido en vivo y el relámpago del clima animado ya no redibujan la barra 60 veces por segundo. Se ven igual.

## 1.18.4 — 2026-12-15

### Mejoras
- **Menos consumo, sin cambiar cómo se ve:** el uso de la GPU (lo más caro de leer) se actualiza cada 2 s; con la barra oculta o la sesión bloqueada se pausan las animaciones (disco, ecualizador, clima); el clima animado se detiene si el widget está apagado; las imágenes de los temas con dibujo se generan una sola vez; los estilos de sistema y del reloj solo se redibujan cuando cambia lo que se ve.

## 1.18.3 — 2026-12-14

### Mejoras
- **Centro de control desde el ícono de red:** tocar las barritas del Wi-Fi abre el centro de control de Atilion (Wi-Fi, Bluetooth, modo oscuro, teclado, volumen y brillo). Se quitó el botón aparte, así la barra tiene uno menos. Los ajustes rápidos de Windows siguen en el mismo panel.

## 1.18.2 — 2026-12-14

### Mejoras
- **Menús al instante:** el menú del clic derecho ya no aparece de a poco. Usaba el fundido de menús de Windows; ahora se abre de golpe en toda la app.

## 1.18.1 — 2026-12-14

### Cambios
- Se vuelve a lo de 1.17.0 y se conserva solo el **tema Cristal**. Vuelve el botón del centro de control propio, y se quitan la opción de la tecla Windows y los ajustes de consumo de 1.18.0.

## 1.18.0 — 2026-12-14

### Mejoras
- **Tema Cristal:** barra 100 % transparente, sin tinte ni desenfoque, con vidrio solo en los bordes (un filo de luz y un reflejo suave). Una sombra tenue detrás del texto lo deja leer sobre cualquier fondo.
- **La tecla Windows abre el buscador de Atilion (opcional):** clic derecho en la barra → «La tecla Windows abre el buscador de Atilion». Las combinaciones (Win+E, Win+D…) siguen siendo de Windows, y el menú Inicio de Windows queda en el logo de inicio o Ctrl+Esc. En juegos y con la sesión bloqueada no se toca.
- **Centro de control de Windows desde el ícono de red:** se quitó el botón del centro de control propio; las barritas del Wi-Fi abren el de Windows.
- **Menos consumo:** con la barra oculta o la sesión bloqueada se pausan las animaciones (disco, ecualizador, clima); las imágenes de los temas con dibujo ya no se regeneran al cambiar cualquier opción; los estilos de sistema y del reloj solo se redibujan cuando cambia lo que se ve.

## 1.17.0 — 2026-12-13

### Mejoras
- **Tema Aluminio:** inspirado en el escritorio de Mac. Barra de vidrio esmerilado (clara u oscura según Windows), filetes finísimos, paneles gris perla o grafito y el azul de sistema como acento.
- **Forma Vidrio esmerilado:** widgets translúcidos con un filete de luz arriba e íconos en squircle de color, como los de las apps. Combinala con el tema Aluminio para el look completo.

## 1.16.0 — 2026-12-13

### Mejoras
- **Tipografía elegible:** menú nuevo con clásicas (Segoe UI, Bahnschrift, IBM Plex Sans, Nunito, Space Grotesk, Lexend, JetBrains Mono) y épicas (Orbitron, Audiowide, Rajdhani, Bebas Neue, Russo One, Atilion Pixel y VT323). Todas de libre uso (licencia OFL), incluidas con sus licencias.
- **Música:** estilos Onda, Casete, Carátula y Marquesina.
- **Reloj:** estilos Analógico, Tarjetas, Anillo del día, Matriz de LED y En palabras.
- **Clima:** estilos Animado, Termómetro, Próximas horas y Cielo.
- **Sistema:** estilos Barras, Gráfico en vivo, Medidores, Celdas y Semáforo (con el disco de Windows).

## 1.15.0 — 2026-12-13

### Mejoras
- **Tema y forma, separados:** «Estilo» ahora se llama **Tema** y pone los colores de todo (barra, paneles, menús, acento y widgets). «Tema de widgets» ahora es **Forma de widgets** y solo cambia la forma de los botones, con los colores del tema elegido: cualquier forma combina con cualquier tema.
- **22 formas, con muestra en el menú:** las básicas, las épicas (ahora solo su forma: horizonte, reflejo, brillo desde abajo, doble filete, escarcha y esquinas cortadas) y seis nuevas: Píldora, Esquinas, Subrayado, Contorno, Relieve y Bloque.
- Si tenías un héroe o una consola como tema de widgets, la forma vuelve a batsistemas y el tema sigue igual.

## 1.14.1 — 2026-12-13

### Mejoras
- **Instalador con la marca batsistemas:** ícono de Atilion en el archivo y en la ventana, barra de título oscura, casillas en lima y pie con los servicios.
- **Ícono de Atilion:** la app ya no muestra el ícono genérico de Windows en el menú Inicio, el explorador y «Aplicaciones instaladas».

## 1.14.0 — 2026-12-13

### Mejoras
- **Estilos modernos rediseñados:** cada uno tiene ahora su motivo en la barra, los menús y los paneles: cintas de luz en curva (Degradé), cielo con estrellas y luna (Medianoche), tubo de neón con núcleo blanco (Neón), trenzado de fibra con brillo (Carbono), cortinas de luz que ondulan (Aurora) y sol retro en franjas sobre sierras (Atardecer). Degradé, Medianoche y Neón siguen el color de acento.
- **Submenús al instante:** se quitó la animación de aparición.

## 1.13.1 — 2026-12-13

### Arreglos
- **Clic derecho y menús más rápidos:** con los estilos de héroes, guerreros y consolas, los menús y paneles redibujaban la trama de fondo cada vez que se abrían. Ahora la trama se prepara una sola vez como imagen y se ve igual.

## 1.13.0 — 2026-12-13

### Mejoras
- **Consolas y dibujos rediseñados:** cada paquete tiene ahora su trama en la barra y en los paneles: rejilla y botones (Gris 16 bits), píxeles de 8 bits (Cartucho), matriz de puntos LCD (Bolsillo LCD), burbujas sobre un corte uva y menta (Plástico translúcido), reflejo de piano y luz azul (Negro brillante), piso de neón en perspectiva (Arcade), nubes con contorno negro (Dibujo animado) y estelas verdes (Blanco y verde). Esquinas más suaves y, con el paquete completo, el acento del color de la consola.

## 1.12.0 — 2026-12-13

### Mejoras
- **Héroes rediseñados:** colores más vivos, cortes en diagonal de color pleno (Aura, Telaraña, Amazona, Mercenario, Fotón), franjas de color en el borde (Reactor, Furia verde, Amazona) y tramas más marcadas: capa roja al viento, nubes de tormenta, reflector sobre la ciudad, brasas, grietas que brillan, chispas y zarpazos curvos en lugar de líneas rectas. El texto se sigue leyendo bien.

## 1.11.1 — 2026-12-13

### Mejoras
- **Guerreros del ki rediseñados:** cada uno tiene ahora un motivo propio y colores más fuertes: bloque naranja con franja azul y líneas de impacto, aura dorada en puntas con chispas, llamas cian en dos tonos, aire caliente ondulante, hombreras blancas curvas, capa al viento, cúpulas brillantes con gema, anillos de presión en el rayo y rocas que levitan. El texto se sigue leyendo bien.

## 1.11.0 — 2026-12-13

### Nuevo
- **Guerreros del ki:** once estilos inspirados en luchadores de anime y sus transformaciones, solo por colores y energía (sin nombres, emblemas ni personajes): Gi naranja, Melena dorada, Aura azul, Plata serena, Príncipe guerrero, Guerrero verde, Emperador helado, Bio, Rosa mágico, Onda de energía y Aura legendaria. Tramas de aura de ki, chispas, placas de armadura, vapor, remolinos y un rayo de energía. Están en Estilo → Guerreros del ki.

## 1.10.0 — 2026-12-13

### Nuevo
- **Diez héroes más:** Asistente HUD (interfaz holográfica cian con retícula, arcos de visor y escaneo), Abismo, Luz esmeralda, Espía, Mercenario, Llamarada, Plata cósmica, Fotón, Ilusión y Simbionte. Motivos curvos y suaves (olas, radar, llamas, nebulosas, zarcillos…), sin nombres, emblemas ni personajes. Están en Estilo → Héroes.

## 1.9.1 — 2026-12-13

### Mejoras
- **Héroes más sutiles:** los íconos, cajitas, marcos de widgets y paneles de los estilos de héroes tienen esquinas redondeadas (mínimo 8 px) y filetes finos y translúcidos, en lugar de esquinas casi rectas y bordes llenos.

## 1.9.0 — 2026-12-13

### Nuevo
- **Héroes:** doce paquetes inspirados en superhéroes, sin nombres, emblemas ni personajes: Reactor, Héroe clásico, Trueno, Noche gótica, Hechicero, Aura, Furia verde, Telaraña, Rayo veloz, Amazona, Estrella y Garra. Cada uno tiene una trama dibujada (rayos, runas, telaraña, ciudad de noche, estelas…) en la barra y, más suave, en los paneles y menús. Con el paquete completo, los botones e insignias toman el color del héroe.

### Mejoras
- **Estilos en categorías:** el menú Estilo queda en clásicos, Modernos, Consolas y dibujos y Héroes; Tema de widgets, en Básicos, Épicos, Consolas y dibujos y Héroes.

## 1.8.0 — 2026-12-12

### Nuevo
- **Consolas y dibujos:** ocho paquetes que cambian de un toque la barra, los widgets, los paneles y los menús, inspirados en épocas de consolas y en dibujos animados (sin marcas ni personajes): Gris 16 bits, Cartucho, Bolsillo LCD, Plástico translúcido, Negro brillante, Arcade, Dibujo animado y Blanco y verde. Están en Estilo → Consolas y dibujos; los temas también se pueden combinar desde Tema de widgets.
- Los paquetes claros pasan el texto de la barra, los paneles y los menús a oscuro.

## 1.7.4 — 2026-12-12

### Arreglos
- **Paneles con el estilo de la barra**: con «Paneles con el tono del fondo de pantalla» activado, los paneles quedaban con el borde del estilo pero el fondo teñido. Ahora, con un estilo de barra nuevo, el fondo es el del estilo; el tono del fondo de pantalla queda para los estilos clásicos.

## 1.7.3 — 2026-12-12

### Arreglos
- **Paneles y menús con el estilo de la barra**: con un tema de widgets elegido, los paneles seguían casi iguales y el estilo de la barra no se notaba. Ahora un estilo de barra nuevo (Degradé, Medianoche, Neón, Carbono, Aurora o Atardecer) se aplica siempre a paneles y menús, salvo con el tono del fondo de pantalla, el estilo claro o la opción apagada.

## 1.7.2 — 2026-12-12

### Mejoras
- **Paneles con el estilo de la barra**: con el tema de widgets de siempre y un estilo de barra nuevo (Degradé, Medianoche, Neón, Carbono, Aurora o Atardecer), los paneles desplegables llevan ese fondo, con su borde y divisores del color de acento. Un tema de widgets elegido y el tono del fondo de pantalla siguen mandando. Se apaga en «Paneles con el estilo de la barra».
- Los menús de clic derecho toman el mismo fondo que los paneles.

## 1.7.1 — 2026-12-12

### Mejoras
- **Menús con estilo**: los menús de clic derecho toman el tema de widgets (el mismo fondo y borde que los paneles, y el tono del fondo de pantalla si está activado); con el tema de widgets de siempre y un estilo de barra nuevo, llevan ese estilo. El resaltado usa tu color de acento. Se apaga en «Menús con el tema y el estilo elegidos»; en el estilo claro quedan como antes.

## 1.7.0 — 2026-12-12

### Nuevo
- **Widget de Epic Games:** tus juegos instalados, el que estás jugando y el último que jugaste. Tocar un juego
  lo abre con el launcher. Lee lo que Epic deja en tu PC, sin usar tu cuenta. Como Epic no guarda cuándo
  jugaste cada juego, Atilion lo anota a partir de ahora.
- **Seis temas de widgets nuevos:** Synthwave, Holograma, Magma, Oro, Ártico y Cyberpunk.
- **Seis estilos de barra nuevos:** Degradé, Medianoche, Neón, Carbono, Aurora y Atardecer (en Estilo).

## 1.6.2 — 2026-12-12

### Nuevo
- **Papelera en el dock:** al final de los íconos. Se ve llena o vacía, se abre con un clic y se vacía desde el
  clic derecho (con la confirmación de Windows). Los archivos que se le sueltan encima van a la papelera.
- **Paneles con el tono del fondo de pantalla:** opción en el menú que tiñe los paneles con el color dominante del
  fondo, siempre oscuro para que se lea.

### Corregido
- **Barra flotante:** el margen alrededor de la barra se veía negro; ahora se ve el fondo de pantalla. En
  Windows 11 las esquinas las redondea el propio Windows.

## 1.6.1 — 2026-12-12

### Nuevo
- **Estilo «Anillos» para el widget de sistema:** CPU, RAM y GPU como círculos que se llenan, con el porcentaje
  adentro. Se ponen ámbar o rojo si la temperatura se acerca al límite de alerta. Se elige en «Estilo del
  sistema».
- **Nombre de la app al pasar el mouse:** un cartelito sobre el ícono del dock aparece al instante. En las apps
  abiertas se va cuando aparece la vista previa. Se apaga desde el menú del dock.

## 1.6.0 — 2026-12-12

### Nuevo
- **Barra flotante:** separada de los bordes de la pantalla, con esquinas redondeadas. Las ventanas siguen sin
  taparla y los clics en el margen pasan al escritorio. Se activa en Posición → Flotante (por ahora, solo en la
  barra principal).
- **Centro de control:** un ícono nuevo en la cajita de estado abre un panel con Wi-Fi, Bluetooth, modo oscuro,
  idioma del teclado, recorte de pantalla, pantallas, volumen, brillo y batería. No molestar y luz nocturna
  quedan en los ajustes rápidos de Windows, porque Windows no deja cambiarlos desde otro programa. El ícono se
  puede ocultar en Widgets → Barra.

## 1.5.4 — 2026-12-12

### Corregido
- **Volumen por app (otro intento):** las sesiones de audio se leen a mano y el control de volumen se pide de
  dos formas. Si Windows no da el control común, se usa el volumen por canal; en ese caso silenciar una app la
  pone en 0 y al quitar el silencio vuelve a su nivel anterior.

## 1.5.3 — 2026-12-12

### Corregido
- **Volumen por app:** el control de volumen de cada app se le pide directo a Windows. Antes fallaba con
  «sesión sin control de volumen» y no aparecía ningún control, ni el de Spotify. Si vuelve a fallar, el
  mensaje muestra el código de Windows.
- **La barra de Windows ya no asoma:** al salir de un juego o sacar una captura, Windows la volvía a mostrar
  unos segundos. Ahora se esconde en cuanto aparece.

## 1.5.2 — 2026-12-11

### Corregido
- **La isla dinámica ahora tiene lugar:** si la barra está llena, cuando la isla tiene algo para mostrar se
  pliega detrás de » el widget menos importante, y vuelve cuando la isla se va. No repite la canción si el
  widget de música está a la vista.
- **Volumen por app:** la lista de apps del panel de sonido se lee como lo hace el mezclador de Windows. Si
  igual sale vacía, el mensaje dice cuántas salidas y sesiones de audio vio, para poder diagnosticarlo.
- **Estado del sistema:** los valores de memoria y de red ya no se cortan; el nombre de la placa de video y la
  fuente de la temperatura pasan al globo.

## 1.5.1 — 2026-12-09

### Corregido
- **Isla dinámica que no aparecía:** ahora avisa la canción nueva aunque Spotify tarde en pasar a
  «reproduciendo», muestra lo que suena si el widget de música está apagado o plegado, se presenta la primera
  vez y, si hay poco lugar, recorta el texto antes de esconderse.

## 1.5.0 — 2026-12-09

### Nuevo
- **Isla dinámica:** una pastilla en el espacio libre de la barra con lo importante del momento: el partido en
  vivo de tus equipos, la reunión o el evento que está por empezar, el foco corriendo y las alertas de clima.
  Avisa también cuando cambia la canción o el contexto. Se agranda unos segundos cuando algo cambia (un gol) y
  al tocarla abre lo que muestra. Se apaga en Widgets → Barra.
- **Contextos automáticos:** reglas que cambian de perfil solas según lo que estás haciendo: jugando, en una
  llamada (micrófono o cámara en uso), en un horario, conectado a una red Wi-Fi, con varias pantallas o usando
  un programa. Al terminar, vuelven tus widgets. Se configuran en Perfil → Contextos automáticos….

## 1.4.9 — 2026-12-09

### Corregido
- **Sonido · volumen por app:** busca las apps en todas las salidas de audio (Windows deja mandar cada app a
  una distinta), así aparecen Spotify y el resto. Si Windows no responde, el panel dice por qué en lugar de
  «ninguna app».

## 1.4.8 — 2026-12-09

### Nuevo
- **Barra en varias pantallas:** clic derecho → Monitor donde va la barra → «Barra también en las otras
  pantallas». Cada pantalla extra tiene Inicio, las ventanas abiertas en ella y el reloj, con el mismo tema.
- **Arrastrar widgets:** mantené Ctrl y arrastrá un widget en la barra para cambiarlo de lugar dentro de su zona.
- **Formatos según la región de Windows:** hora de 12 o 24 horas, orden día/mes, primer día de la semana del
  calendario y °C o °F (con km/h o mph). Se pueden forzar en «Formato de hora y temperatura».

## 1.4.7 — 2026-12-09

### Corregido
- **Ventanas que no abrían:** «Nuevo evento» del calendario, «Ordenar widgets…» y otras ventanas de Atilion
  fallaban al mostrar sus textos de ayuda. Si alguna vez una no puede abrirse, ahora aparece un aviso.

## 1.4.6 — 2026-12-09

### Nuevo
- **Eventos propios en el calendario:** tocá un día para agregar uno, con hora o de todo el día. Los días con
  eventos llevan un punto, y en la agenda se pueden editar o borrar. Avisa 15 minutos antes y a la hora (los
  de todo el día, a las 9). Si el título termina en «cada año», se repite (cumpleaños, aniversarios).

### Corregido
- **«Ordenar widgets…»** no abría la ventana.
- **Paneles:** barras de desplazamiento finas con los colores del tema, y en el tema Translúcido el fondo de
  los paneles es más opaco para que se lea bien.

## 1.4.5 — 2026-12-09

### Corregido
- **Fútbol: «400 (Bad Request)»:** si ESPN rechaza la forma de pedir los partidos, Atilion prueba otras
  (el día de hoy, la fecha en curso, la ficha y el calendario de cada equipo) y recuerda cuál funciona.

## 1.4.4 — 2026-12-09

### Corregido
- **Fútbol se quedaba en «buscando…»:** los pedidos de resultados cortaban antes de tiempo y el widget no
  mostraba el error. Ahora los pedidos son más livianos, se reintenta solo cada 2 minutos y el panel tiene
  «Reintentar».

### Mejorado
- **Fútbol:** por cada equipo, el **próximo partido** (día, hora, local o visitante) y los **últimos
  resultados** aunque sean de hace semanas. **Alerta de partido** 30 minutos antes, cuando empieza, en cada gol
  y al final. La primera vez revisa todas las ligas; después recuerda dónde juega cada equipo.

## 1.4.3 — 2026-12-09

### Nuevo
- **Memoria en «Recursos de la PC»:** la lista de apps que más memoria usan ahora tiene una ✕ para cerrarlas
  (como la X de la ventana: si hay algo sin guardar, la app pregunta) y un botón **Liberar memoria**, que vacía
  la memoria de trabajo de tus programas. Es un alivio temporal: nunca toca la app que estás usando ni el
  sistema, y no pide permisos de administrador.

### Mejorado
- El menú de widgets está agrupado en Barra, Herramientas, Información y Dock, y los menús se desplazan si no
  entran en la pantalla.

### Quitado
- El botón de Descargas del dock: las últimas descargas están en el panel Archivos.

## 1.4.2 — 2026-12-09

### Nuevo
- **Archivos:** mini explorador en el dock con Este equipo, Descargas, Documentos e Imágenes (y Escritorio,
  Música, Videos y Papelera), los discos con su espacio libre y las últimas descargas.
- **Ordenar widgets:** clic derecho → Widgets → «Ordenar widgets…». Cada zona de la barra se ordena por separado.

### Mejorado
- El botón Apps ahora es estilo terminal: «apps» con el cursor titilando.

### Corregido
- Las apps agregadas desde el botón Apps se veían con íconos chicos y con bordes: ahora usan el mismo ícono
  que el dock.
- El ícono propio del Explorador no aparecía cuando estaba anclado en Windows 11.

## 1.4.1 — 2026-12-09

### Nuevo
- **Alertas meteorológicas oficiales** en el clima: Argentina (SMN), Estados Unidos (NWS) y Europa (MeteoAlarm).
  Punto de color en el botón según el nivel, detalle en el panel (tocá la alerta) y aviso cuando aparece una
  amarilla o mayor. Se apagan desde clic derecho → Estilo del clima. En otros países no hay fuente pública.
- **Widget de GitHub:** pull requests que te pidieron revisar, la CI de los tuyos y avisos sin leer, con aviso
  cuando te piden una revisión o falla la CI. Se conecta con un token personal ([instructivo](GITHUB.md)).
- **Widget de Playnite:** lo que estás jugando, recientes y favoritos de todas tus tiendas; tocás un juego y
  Playnite lo abre. Necesita la extensión «Atilion» para Playnite ([instructivo](docs/playnite.md)).
- **Sección Apps** en el dock: un botón junto a Inicio con tus apps más usadas, sin ocupar lugar en la barra.
  Clic derecho en una app anclada → «Mover a Apps…».
- **Ícono propio para el Explorador** en el dock (se puede volver al clásico desde el menú).

### Mejorado
- **Los temas de widgets ahora se aplican a todos los widgets** (recursos de la PC, clima, música y el resto).
- **Fútbol:** elegí hasta 2 equipos y las ligas que quieras seguir desde el mismo panel; muestra el partido en
  vivo, el próximo y los últimos 3 resultados de cada equipo, y la fecha de cada liga.
- **Notas:** también se agregan desde el buscador escribiendo `nota …` (por ejemplo `nota pagar la luz 18:30`).

### Corregido
- Los botones de agregar en Notas y Fútbol no abrían nada en algunas PCs: ahora el diálogo se abre después de
  cerrar el panel y, si algo falla, se avisa en pantalla.

## 1.4.0 — 2026-12-09

### Nuevo
- **Barra adaptable:** si no entran todos los widgets (pantallas chicas o muchas apps abiertas), los menos
  importantes se pliegan y aparece **»**. Tocándolo se ven los widgets plegados en lugar del dock; se vuelve
  solo a los pocos segundos de sacar el mouse. El logo y las apps nunca quedan tapados.
- **Calendario del reloj con feriados de Argentina** (oficiales, de argentinadatos.com; sin internet, los fijos,
  Carnaval y Viernes Santo) y **agenda** de los próximos 7 días si cargaste calendarios.
- **Widgets nuevos** (apagados de fábrica; clic derecho → Widgets):
  - **Dólar:** blue y oficial en la barra con ▲/▼ contra el cierre de ayer; en el panel, todas las cotizaciones.
  - **Fútbol en vivo:** el próximo partido de tu equipo (la Selección de fábrica) en la liga argentina, copas,
    Mundial, Eliminatorias, Champions y ligas europeas; resultado en vivo y aviso de cada gol.
  - **Estado de servicios:** Claude, ChatGPT, GitHub, Discord y Cloudflare según sus páginas de estado, con aviso
    si alguno se cae. WhatsApp no publica su estado: abre los reportes de Downdetector.
  - **Notas y tareas** con recordatorio (`15m`, `2h`, `18:30`, `21hs`, `mañana 9`).
  - **Velocidad de internet:** bajada, subida y latencia, con historial de las últimas mediciones.
- **Traductor rápido:** seleccioná texto en cualquier app y apretá `Ctrl+Alt+T`, o escribí `tr …` en el buscador.
  Español ↔ inglés, detecta el idioma solo.
- **Modo juego:** cuadros por segundo también con RivaTuner solo (sin Afterburner) y, al terminar, resumen con
  FPS promedio, uso de GPU y temperaturas máximas.
- **Temas de widgets:** **Translúcido** (se ve el fondo de pantalla), **Neón**, **CRT retro**, **Aurora**,
  **Papel** y **Alto contraste**.

### Mejorado
- **Primera instalación más liviana:** arrancan prendidos solo recursos de la PC, música, clima, brillo,
  mantenimiento y notificaciones, así en pantallas chicas (1440×900 o menos) se ven el logo y las apps del dock.
  El resto se prende desde el asistente de bienvenida o clic derecho → Widgets. Quien actualiza conserva sus widgets.
- **Temperatura de CPU** también desde **Core Temp**, **AIDA64** (con memoria compartida) y el servidor web de
  **LibreHardwareMonitor**, además de MSI Afterburner, HWiNFO y LibreHardwareMonitor/OpenHardwareMonitor.
  Sin ninguno de esos programas abiertos, Windows no informa la temperatura de forma confiable.

## 1.3.0 — 2026-12-07

Incluye todo lo de la 1.2.0 (que no llegó a publicarse) y además:

### Nuevo
- **Widget de Codex:** igual al de Claude, para quien usa Codex CLI. Lee el registro local (`~/.codex`) y muestra
  el porcentaje usado del límite de 5 horas y del semanal, cuándo se reinicia cada uno, los tokens de hoy y de la
  semana por modelo y si Codex está trabajando. Sin uso en la PC, lleva al uso de la cuenta en chatgpt.com.
  Aparece solo si Codex se usó en esta PC.
- **Transparencia de la barra:** clic derecho → *Transparencia de la barra*, seis niveles. Vale para todos los
  estilos (transparente, vidrio, oscuro y claro).
- **Temas de widgets:** clic derecho → *Tema de widgets*. Cambian solo la apariencia de los widgets, las cajitas y
  los paneles:
  - **batsistemas** (por defecto): el aspecto de siempre, azul noche con borde de acento y resplandor.
  - **Cristal**: vidrio claro y formas redondeadas.
  - **Terminal**: negro, esquinas rectas y línea de acento.
  - **Minimal**: sin fondos ni bordes, solo el contenido.

## 1.2.0 — no publicada (incluida en la 1.3.0)

### Nuevo
- **Próxima reunión junto al reloj:** lee tus calendarios de Google u Outlook (dirección iCal privada), muestra
  cuánto falta y, 10 minutos antes, el botón **unirse** a Meet, Teams o Zoom. Aviso 2 minutos antes y agenda
  de hoy y mañana en el panel.
- **Mezclador de sonido:** tocando `vol` se elige la salida (parlantes, auriculares, HDMI) y se ajusta el volumen
  de cada app por separado.
- **Notificaciones en la barra:** la campana muestra cuántas llegaron y abre un panel agrupado por app.
- **Batería de Bluetooth:** auriculares, mouse y teclado conectados, en la cajita de indicadores.
- **Descargas recientes en el dock:** contador, animación al llegar una descarga y archivos para abrir o arrastrar.

### Mejorado
- La cajita de indicadores tiene partes separadas: red → ajustes rápidos, vol → mezclador, bt → Bluetooth,
  bat → energía.

## 1.1.1 — 2026-12-07

### Corregido
- **Buscar actualizaciones** decía «sin conexión con el servidor» en las PCs que probaron las primeras versiones:
  quedaba guardada la dirección vieja de Franja. Ahora se corrige sola, y si el servidor responde pero no
  encuentra el archivo de versiones, el aviso lo dice con claridad.

### Mejorado
- Logo de inicio más grande (ocupa casi todo el alto del botón, en los tres tamaños de barra).
- Buscador más ancho y más alto, con el texto «buscar apps, archivos, cuentas…».

## 1.1.0 — 2026-12-07

Primera versión con el nombre **Atilion**.

### Nuevo
- **Nombre nuevo:** Franja pasa a llamarse Atilion. Al instalar se quita Franja y la primera vez que arranca
  se copian los ajustes y perfiles de `%APPDATA%\Franja` (la carpeta vieja no se toca).
- **Logo de inicio propio:** una `a` minúscula de terminal con cursor `_` parpadeando. Al presionarlo se aprieta,
  rebota, larga un anillo de luz, la `a` se vuelve a tipear, baja una línea de barrido y la cruza un brillo.
  Alternativas: Lucero, batsistemas `b_`, Terminal `>_` y Ventanas.
- **Temas de color:** Lima (batsistemas), Ámbar, Cian, Violeta, Coral y Hueso.
- **Red, volumen y batería** en una cajita estilo terminal: barras de señal reales, volumen con la rueda del mouse,
  silencio con el clic del medio y porcentaje de batería en notebooks.
- **Actualizaciones:** aviso en la barra cuando hay una versión nueva; nada se descarga ni se instala sin tocar el
  botón. Se comprueba tamaño y huella SHA-256 del instalador. Sin claves ni tokens dentro del programa.
- **Varios monitores y escalas:** elegir en qué monitor va la barra; se ajusta sola al cambiar la escala.
- **Asistente de bienvenida, perfiles** (Trabajo, Juegos, Taller) y **atajos de teclado** configurables.
- **Registro de errores** en `%APPDATA%\Atilion\log.txt`, con rotación.
- **Widget de Claude:** si en la PC no se usa Claude Code (trabajo en la web o la nube), lleva al uso de la cuenta
  en claude.ai.

### Mejorado
- Menos consumo en reposo (menos refrescos y animaciones baratas).
- Windows 10: alternativas para el vidrio esfumado y las esquinas.
- Widget de red: ícono limpio y el gráfico al costado. Portapapeles con ícono propio.
- Código ordenado: un control por widget, lógica en `Services/` y pruebas automáticas.

## 1.0.0

Primera versión, como **Franja**: dock de apps agrupadas con vistas previas, buscador con conversiones y
comandos, distribuciones de ventanas y escritorios virtuales, bandeja del sistema propia, vidrio esfumado y
widgets (recursos, Claude, música, clima, Steam, red, brillo, foco, portapapeles, mantenimiento, Google Home e IA).
