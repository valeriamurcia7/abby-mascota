# Abby 🌻 — tu compañera de escritorio

Aplicación web estática con los **15 stickers originales recortados** de la hoja de Abby, temporizador Pomodoro y bloc de notas.

## Incluye

- 15 stickers PNG con fondo transparente, usados directamente como imágenes (no SVG).
- Abby empieza con su expresión feliz de ojos en arco `^ ^` (`03-feliz-ojos-arco.png`).
- Selector para probar cada uno de los 15 stickers.
- Cambio de expresión al saludar, iniciar el Pomodoro y arrastrar a Abby.
- Pomodoro con concentración, pausa corta y pausa larga; duraciones editables.
- Notas con guardado automático en `localStorage` del navegador y exportación a `.txt`.
- Diseño adaptable a escritorio y móvil.

## Ejecutar localmente

No requiere instalación ni dependencias. Abre `index.html` en un navegador moderno. Para evitar restricciones del navegador con archivos locales, también puedes iniciar un servidor estático desde esta carpeta:

```bash
python3 -m http.server 8000
```

Abre `http://localhost:8000`.

## Publicar en GitHub Pages

1. Crea un repositorio público en GitHub, por ejemplo `abby-mascota`.
2. Sube el contenido completo de esta carpeta (incluidas `assets/stickers/`).
3. En **Settings → Pages**, elige **Deploy from a branch**, selecciona `main` y `/ (root)`.
4. Guarda. GitHub Pages publicará la aplicación en la URL que indique el panel.

## Stickers y orientación

Los 15 recortes se conservan sin espejar en los archivos originales. El sticker **15 (`15-arrastrada-lateral.png`) muestra a Abby de perfil mirando hacia la derecha**: la aplicación puede mostrarlo espejado horizontalmente cuando se necesite que mire a la izquierda. Los stickers frontales no necesitan espejado. Los stickers 02 y 07 incluyen líneas de movimiento y se pueden espejar si se quiere invertir la dirección del desplazamiento; sus trazos decorativos también se invertirán.

## Datos y privacidad

Las notas se guardan en el almacenamiento local del navegador (`localStorage`) del dispositivo donde se escriben. No se envían a un servidor ni se sincronizan entre dispositivos. Descargar las notas crea un archivo `.txt`.

## Estructura

```text
abby-public/
├── index.html
├── styles.css
├── app.js
├── README.md
└── assets/
    └── stickers/  # 15 PNG originales recortados
```
