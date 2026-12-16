# Para estudiar

Herramientas sencillas para estudiar.

- [Pomodoro](#pomodoro): temporizador con estadísticas.
- [Teclea](#teclea-mecanografía): aprender mecanografía con el teclado español del iMac.

## Pomodoro

Temporizador Pomodoro con estadísticas, sonidos naturales y citas para estudiar con atención.
Funciona en el navegador, se puede instalar como app (PWA) y sigue funcionando sin conexión
después de la primera visita.

- App: [`pomodoro/`](pomodoro/)
- Citas en PDF: [`pomodoro/citas-pomodoro.pdf`](pomodoro/citas-pomodoro.pdf)
- Créditos de sonidos e icono: [`pomodoro/sonidos/CREDITOS.md`](pomodoro/sonidos/CREDITOS.md)

Los ajustes y el historial se guardan solo en el navegador (`localStorage`); no se envía nada a ningún servidor.

### Publicar con GitHub Pages

1. En el repositorio, ve a **Settings → Pages**.
2. En **Build and deployment → Source**, elige **Deploy from a branch**.
3. Elige la rama `master` y la carpeta `/ (root)`, y pulsa **Save**.

Al cabo de un par de minutos estará en `https://vidal3375.github.io/Para-estudiar/`
(la raíz muestra un menú con las dos aplicaciones).

### Probarlo en local

El service worker no funciona abriendo el archivo directamente (`file://`); hace falta un servidor:

```bash
python3 -m http.server 8000
```

y abrir `http://localhost:8000/pomodoro/`.

## Teclea (mecanografía)

Curso de mecanografía para el teclado **español (ISO)** de Apple, pensado para **10 minutos al día**.

- App: [`mecanografia/`](mecanografia/)
- **20 etapas progresivas**: fila central (F J, D K, S L, A Ñ, G H), fila superior, fila inferior,
  coma y punto, mayúsculas, tildes y diéresis (tecla muerta ´), signos ¿? ¡! ; :, números,
  textos completos y maestría.
- **Sesión diaria** en tres partes: calentamiento (20 %, con más peso para las teclas que más fallas),
  lección de la etapa (50 %) y el juego «Lluvia de palabras» (30 %). La duración se puede cambiar
  (5, 10, 15 o 20 minutos).
- Una etapa se supera con **90 % de precisión** y la velocidad mínima de la etapa (de 5 a 22 palabras
  por minuto, contando 5 pulsaciones como una palabra). Estas metas son criterio propio de la app,
  no de una norma oficial.
- Teclado en pantalla con colores por dedo, aviso del dedo que toca, estrellas, racha de días,
  calendario, gráfica de velocidad y lista de teclas difíciles.
- Si el Mac no está configurado con el teclado Español, la app lo detecta y avisa.

### Instalarla en el iMac como una app

Con macOS Sonoma (14) o posterior:

1. Abre en **Safari** `https://vidal3375.github.io/Para-estudiar/mecanografia/`.
2. Menú **Archivo → Añadir al Dock…** y pulsa **Añadir**.

Aparece como una app más en el Dock y en Launchpad, con su propia ventana, y funciona sin conexión
después de la primera visita. El progreso se guarda solo en ese Mac.

## Licencias

- **Código y contenido propio** (HTML, JavaScript, `sw.js`, manifiesto, README y el PDF de citas):
  licencia abierta [MIT](LICENSE).
- **Sonidos e icono**: obras de terceros con sus propias licencias libres (CC0, dominio público,
  CC BY-SA 3.0 y CC BY-SA 4.0). Autores, fuentes, licencias y cambios realizados en
  [`pomodoro/sonidos/CREDITOS.md`](pomodoro/sonidos/CREDITOS.md); los mismos créditos aparecen
  dentro de la app, en **Ajustes → Créditos**.
