# Widget de GitHub: cómo activarlo

El widget muestra, en la barra y en su panel:

- **Para revisar:** los pull requests en los que te pidieron revisión.
- **Tus pull requests:** los abiertos, con el estado de la CI (✓ pasó, … en curso, ✗ falló).
- **Avisos sin leer:** tu bandeja de notificaciones de GitHub.

Avisa con un cartel cuando te piden una revisión nueva o cuando falla la CI de un PR tuyo.
Se actualiza cada 3 minutos. **Solo lee:** no comenta, no aprueba ni cambia nada.

## Pasos

1. Clic derecho sobre la barra → **Widgets** → **GitHub (revisiones, CI y avisos)**.
2. Tocá el widget y después **Crear token**. Se abre GitHub con el token ya preparado
   (nombre «Atilion» y los permisos `repo` y `notifications` tildados).
3. Elegí un **vencimiento** (por ejemplo 90 días) y tocá **Generate token** al final de la página.
4. **Copiá** el token (empieza con `ghp_`). GitHub lo muestra una sola vez.
5. Volvé al widget y tocá **Pegar token**. Si lo copiaste recién, ya aparece escrito: tocá **Guardar**.

Listo: en unos segundos aparecen tus pull requests.

## Preguntas

**¿Por qué pide el permiso `repo`?** Para ver los pull requests y la CI de repositorios privados. GitHub no
ofrece un permiso «solo lectura» para tokens clásicos. Atilion no usa el token para escribir.

**¿Puedo usar un token de grano fino (`github_pat_…`)?** Sí, y puede ser solo lectura: en
*Settings → Developer settings → Fine-grained tokens*, con acceso a tus repositorios y permisos de
solo lectura en *Pull requests*, *Checks* y *Metadata*. Con ese tipo de token GitHub **no deja leer los avisos**,
así que esa sección no aparece.

**¿Dónde queda el token?** En `settings.json`, cifrado con la protección de datos de Windows: solo se puede
descifrar en esta PC y con tu usuario. No se anota en el registro de errores.

**El widget dice «revisá el token».** Venció o lo borraste en GitHub. Creá uno nuevo y cargalo con **Token…**
en el panel. Para dejar de usarlo: **Desconectar** (y borralo también en GitHub).
