# Tablero de Leyes UX y Heurísticas de Nielsen — Clue

Auditoría UX de la app real **Clue** (seguimiento de ciclo menstrual), hecha para la consigna TI
de Leyes UX, Gestalt y Heurísticas de Nielsen.

- `index.html` — Tablero de Leyes UX (Gestalt + Ley de Jakob, Fitts, Hick, Tesler)
- `heuristicas-nielsen.html` — Tablero de Heurísticas de Nielsen (10 heurísticas, severidad 0-4)
- `styles.css` — estilos compartidos por ambos tableros
- `images/` — capturas reales de la app Clue usadas como evidencia en cada hallazgo

Es un sitio estático simple (HTML + CSS, sin frameworks ni build step), pensado para subir
directo a GitHub y deployar en Vercel sin configuración adicional.

## Ver en local

No hace falta servidor: abrí `index.html` directamente en el navegador, o corré un servidor
liviano desde esta carpeta, por ejemplo:

```bash
python3 -m http.server 8000
```

y entrá a `http://localhost:8000`.

## Subir a GitHub

Desde esta carpeta:

```bash
git init
git add .
git commit -m "Tableros de leyes UX y heurísticas de Nielsen — app Clue"
git branch -M main
git remote add origin https://github.com/<tu-usuario>/<nombre-del-repo>.git
git push -u origin main
```

(Creá antes el repo vacío en GitHub, sin README ni .gitignore, para evitar conflictos al hacer push.)

## Deploy en Vercel

1. Entrá a [vercel.com](https://vercel.com) e iniciá sesión con la cuenta de GitHub del equipo.
2. "Add New… → Project" y elegí el repo que acaban de subir.
3. Como es un sitio estático (sin framework), Vercel lo detecta solo — no hace falta tocar
   ningún setting de build ni output directory. Dale "Deploy".
4. Cuando termine, Vercel te da una URL pública (algo como `nombre-del-repo.vercel.app`) —
   esa es la que se entrega en la consigna.

## Pendientes / evidencia faltante

Algunos principios de Gestalt (Conexión, Cercados, Cerramiento) y algunas heurísticas de Nielsen
(H5 Prevención de errores, H7 Flexibilidad y eficiencia de uso, H9 Ayudar a reconocer/diagnosticar
errores) quedaron marcados como "sin evidencia suficiente" a propósito, porque no se relevó
ninguna captura de la app real que permitiera evaluarlos con precisión sin inventar el hallazgo.
Si consiguen esas pantallas (por ejemplo, un intento de login fallido, o un campo inválido en el
registro), se pueden sumar como tarjetas nuevas siguiendo el mismo formato que ya usan las demás.
