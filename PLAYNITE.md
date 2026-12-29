# Playnite en Atilion

El widget **Juegos de Playnite** muestra en la barra el último juego que jugaste y las carátulas de tu biblioteca,
de todas las tiendas y emuladores que tengas en [Playnite](https://playnite.link) (Steam, Epic, GOG, Xbox, EA,
Ubisoft, emuladores…). Tocás un juego y Playnite lo abre.

## Cómo activarlo

1. Instalá Playnite (gratis) si no lo tenés y sumá tus bibliotecas.
2. Descargá la extensión: [AtilionPlaynite.pext](https://github.com/mannubatt77/atilion-releases/raw/main/AtilionPlaynite.pext).
3. Abrí el archivo con doble clic: Playnite pregunta si querés instalar la extensión «Atilion». Aceptá.
4. Reiniciá Playnite.
5. En Atilion: clic derecho en la barra → **Widgets → Juegos de Playnite**.

En unos segundos aparecen tus juegos. Si el widget sigue diciendo «conectar Playnite», abrí Playnite una vez más
(la lista se actualiza al abrirlo, al cerrar un juego y al actualizar la biblioteca).

## Actualizar la extensión

Si el widget muestra «Actualizar extensión», descargá el archivo de nuevo, abrilo con doble clic y reiniciá Playnite.
La versión 1.2 es la que muestra toda la biblioteca.

## Qué hace la extensión

- Escribe la lista de tus juegos (hasta 120, los instalados primero: nombre, tienda, horas jugadas, última vez y
  dónde están su carátula, fondo e ícono) en
  `%LOCALAPPDATA%\AtilionPlaynite\juegos.json`. Atilion solo lee ese archivo.
- No envía nada a internet, no modifica tu biblioteca ni la configuración de Playnite.
- Para quitarla: Playnite → Complementos → Extensiones → Atilion → Desinstalar.

## Preguntas

**¿Funciona con la versión de Atilion de Microsoft Store?** Sí. La extensión se instala en Playnite, no en Atilion,
y Atilion solo lee el archivo que deja.

**¿Y con Playnite portable?** Sí: la lista se escribe en la misma carpeta de tu usuario, esté donde esté Playnite.
El botón «Abrir Playnite» busca la instalación habitual; en la portable abrí Playnite a mano.

**¿Reemplaza al widget de Steam?** No, son independientes. Si usás Playnite para todo, podés apagar el de Steam.
