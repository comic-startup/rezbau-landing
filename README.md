# rezbau.com

Landing de Rezbau Labs: una sola página estática (HTML + CSS, sin JavaScript ni dependencias), publicada con GitHub Pages en https://rezbau.com.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | La página. Contenido en inglés |
| `tokens.css` | Tokens de diseño (colores, tipografía, espacios, movimiento). Única fuente de valores |
| `styles.css` | Estilos de la página. Solo usa variables de `tokens.css` |
| `BRAND.md` | Identidad: logo, paleta con contraste WCAG, tipografías y reglas de uso |
| `404.html` | Página de error que sirve GitHub Pages |
| `assets/` | Logo (`brand/` originales, SVG vectorizados) y fuentes propias (`fonts/`) |
| `favicon.*`, `icon-*.png`, `apple-touch-icon.png`, `site.webmanifest` | Íconos generados desde `assets/logo-icon.svg` |
| `og-image.png` | Imagen para compartir en redes (1200×630) |
| `robots.txt`, `sitemap.xml`, `CNAME`, `.nojekyll` | Configuración de publicación |

## Ver en local

```bash
python3 -m http.server 8080
# http://localhost:8080
```

Las rutas son relativas, así que también funciona abriendo `index.html`, salvo la 404 (usa rutas absolutas porque GitHub Pages la sirve desde cualquier URL).

## Pendientes

- **Nombre del producto:** se muestra el nombre en clave `MOTHERBOX`. "Mother Box" es un concepto de DC Comics: sirve como nombre interno, pero hay que revisarlo antes de usarlo como nombre público.
- **Idioma:** la landing está en inglés. Falta decidir si queda así o pasa a español.
- La vista previa de la app muestra a propósito una sola pantalla, con una serie **ficticia** (Saltmarsh Signal). No hay editoriales, logos ni personajes reales.
