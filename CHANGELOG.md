# Historial de cambios

Todas las versiones de Atilion (antes **Franja**). Formato: lo nuevo primero.
Las versiones se publican en [atilion-releases](https://github.com/mannubatt77/atilion-releases).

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
