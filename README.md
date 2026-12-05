# Abby 🌻 — tu compañera de escritorio

Aplicación web para acompañarte mientras trabajas o estudias. Incluye temporizador Pomodoro, notas personales y selección de stickers.

## Estado del proyecto

- Interfaz web en `index.html` (CSS y JavaScript incluidos en el propio archivo).
- Pomodoro con concentración, pausa corta y larga; tiempos configurables.
- Notas con guardado automático en el navegador y descarga TXT.
- Galería y cambios de expresión de Abby.
- La app utiliza PNG locales, no SVG.

## Añadir los 15 stickers originales

Coloca los 15 recortes PNG transparentes dentro de `assets/stickers/` con estos nombres exactos:

1. `01-normal-abierta.png`
2. `02-arrastrada-inclinada.png`
3. `03-feliz-ojos-arco.png`
4. `04-sorprendida.png`
5. `05-pensativa-hojita.png`
6. `06-feliz-estrellas.png`
7. `07-arrastrada-movimiento.png`
8. `08-dormida-hojas.png`
9. `09-dormida-capullo.png`
10. `10-dormida-tranquila.png`
11. `11-cansada.png`
12. `12-feliz-saludo.png`
13. `13-feliz-corazones.png`
14. `14-dormida-capullo-zz.png`
15. `15-arrastrada-lateral.png`

El sticker 15 muestra a Abby de perfil mirando a la derecha. Se espeja horizontalmente al arrastrarla hacia la izquierda; al moverla hacia la derecha se usa el original. Los stickers 02 y 07 son frontales/inclinados con líneas de movimiento: solo habría que espejarlos si también quieres invertir esos trazos. Los stickers frontales no requieren espejado.

## Publicar con GitHub Pages

1. Abre **Settings → Pages**.
2. En **Build and deployment**, elige **Deploy from a branch**.
3. Selecciona `main` y `/ (root)`; pulsa **Save**.
4. La dirección se mostrará en ese panel. La URL esperada para este repositorio es `https://valeriamurcia7.github.io/abby-mascota/`.

## Privacidad

Las notas se guardan en el `localStorage` del navegador y del dispositivo donde se escriben. No se envían a un servidor ni se sincronizan entre dispositivos. Descarga un TXT para guardar una copia.

## Uso local

Abre `index.html` con un navegador o ejecuta:

```bash
python3 -m http.server 8000
```

Luego visita `http://localhost:8000`.
