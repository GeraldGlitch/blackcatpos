# BlackCatPOS Web - Landing Page

## Descripción
Landing page estática para promocionar BlackCatPOS, un sistema POS de escritorio.

## Tech Stack
- **HTML5** - Single page
- **Tailwind CSS** - CDN (`cdn.tailwindcss.com`)
- **Google Fonts Inter** - CDN
- **Vanilla JS** - Animaciones, menú mobile, scroll effects
- **Idiomas** - Español/inglés en landing, selector Vanilla JS y preferencia en localStorage
- **legal-language.js** - Sincroniza preferencia de idioma al visitar las páginas legales
- **SVG** - Favicon/icon

## Estructura
```
/
├── index.html          # Landing page (único archivo)
├── terminos.html       # Términos de Uso en español
├── terminos-en.html    # Terms of Use in English
├── privacidad.html     # Política de Privacidad en español
├── privacidad-en.html  # Privacy Policy in English
├── legal-language.js   # Preferencia de idioma en páginas legales
├── style.css           # Vacío (placeholder)
├── icon.svg            # Favicon 1080x1080
├── version.json        # Versión app desktop
├── devmessage.json     # Test mensajes dev
├── images/
│   ├── login.png
│   ├── logos.png
│   ├── og-blackcatpos.jpg   # Imagen Open Graph / X (1200x630)
│   ├── main-dashboard.png
│   ├── manual-dashboard.webp # Captura del dashboard extraída del manual
│   ├── manual-login.webp     # Captura del login extraída del manual
│   ├── rebranding.webp      # Banner histórico PoopPOS → BlackCatPOS
│   └── icon*.png            # Iconos de los 9 módulos
└── .agents/
    ├── gg.md           # Reglas dev
    ├── agents.md       # Este archivo
    ├── db.md           # Estructura DB
    └── map.md          # Pantallas y flujo
```

## Enlaces externos
- **Descarga app**: `https://geraldglitch.itch.io/pooppos`
- **BlackCatCloud**: `https://blackcatcloud.geraldb1996.com/`
- **Tutorial YouTube**: `https://www.youtube.com/embed/52_GPI-v_8w` (primeros pasos y setup inicial)

## Notas
- Sin build tools, sin package.json, sin backend
- Hosteable como archivos estáticos (GitHub Pages, cualquier static server)
- App desktop real NO está en este repo
