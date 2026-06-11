# Handoff — Sitio Web Legalfam 2026

Documento de traspaso del trabajo realizado sobre la landing page de **Legalfam**
(estudio jurídico especializado en Derecho de Familia · La Serena, Chile · cobertura nacional).

> **Última actualización:** 11 de junio de 2026
> **Responsable de la edición:** Bryan Véliz (bryan.veliz@legalfam.cl)

---

## 1. Resumen ejecutivo

Se partió de un `index.html` original (one-page, HTML/CSS/JS puro) y se transformó en un
sitio de **diseño de autor**, se reemplazaron todos los placeholders por **fotos e imágenes
reales del estudio** (optimizadas), se **corrigió la codificación** (acentos/ñ/emojis que venían
rotos), se agregó un **video de fondo**, se incorporó un **pop-up promocional de Día del Padre**,
y se dejó el proyecto **limpio, commiteado en git y empaquetado** para subir a GitHub/Vercel.

- **Tipo:** sitio estático (sin frameworks, sin build).
- **Peso publicable:** ~4,6 MB.
- **Estado:** listo para producción. Quedan solo mejoras opcionales (ver §8).

---

## 2. Ubicaciones importantes

| Qué | Ruta |
|---|---|
| Proyecto / repo local | `C:\Users\Pablo Miranda\legalfam-web-2026` |
| Carpeta LIMPIA para subir | `C:\Users\Pablo Miranda\legalfam-PARA-SUBIR` |
| ZIP desplegable | `C:\Users\Pablo Miranda\legalfam-web-2026.zip` |
| Respaldo de imágenes originales (NO se publica) | `C:\Users\Pablo Miranda\legalfam-web-2026\_originales` |

> ⚠️ **Siempre subir a GitHub desde `legalfam-PARA-SUBIR`** (o el ZIP), nunca desde la
> carpeta del proyecto: esta contiene `_originales` (imágenes pesadas) y `.git`, que rompen
> la carga por arrastre en la web de GitHub.

---

## 3. Estructura de archivos (lo que se publica)

```
legalfam-web-2026/
├── index.html          → la web completa (HTML + CSS + JS en un archivo)
├── giftcard.html       → pop-up de Día del Padre (se carga dentro de un iframe)
├── README.md           → documento de traspaso original
├── handoff.md          → este documento
├── .gitignore
└── assets/
    ├── portadaweb.mp4  → video de fondo del hero
    ├── img/            → imágenes del sitio (optimizadas)
    └── team/           → 10 retratos del equipo (optimizados)
```

Carpetas/archivos que **existen en local pero NO se publican** (ignorados por `.gitignore`):
`_originales/`, `*.zip`.

---

## 4. Diseño y características implementadas

### Sistema de diseño
- **Colores** (`:root`): azul marino `--ink:#0E1F3C`, dorado `--gold:#C9A24B`, crema `--paper:#F7F4EC`.
- **Tipografías:** *Cormorant Garamond* (títulos) + *Outfit* (texto), vía Google Fonts.

### Gestos de diseño de autor añadidos
1. **Intro de carga (preloader):** telón azul que muestra el logo `LEGALFAM.png` con zoom + resplandor dorado y una línea dorada animada; luego sube revelando el hero (~2,5 s).
2. **Riel de capítulos:** índice lateral derecho navegable que se ilumina en oro según la sección activa.
3. **Textura impresa:** capa sutil de grano + viñeta sobre todo el sitio (gravedad editorial).
4. **Manifiesto cinético:** sección oscura con la frase *"Detrás de cada causa hay una familia — y la defendemos como si fuera la nuestra."* que se enciende **palabra por palabra** al hacer scroll.
5. **Hero por palabras:** el titular *"Defendemos lo más importante: tu familia."* entra con máscara editorial, palabra a palabra.
6. **Cursor personalizado** (anillo dorado en desktop), tilt 3D + spotlight en tarjetas, botones magnéticos, marquee de medios, WhatsApp con pulso, contadores animados.

> Todo respeta `prefers-reduced-motion` (se desactivan animaciones) y degrada bien sin JS.

### Hero con video
- Fondo: `assets/portadaweb.mp4` (autoplay, muted, loop, playsinline).
- Poster de respaldo: `assets/img/hero-team.jpg` (foto real del equipo) — se ve mientras carga el video o si no puede reproducirse.

### Pop-up promocional · Día del Padre
- Archivo independiente `giftcard.html`, cargado en un **modal con `iframe`** (aislamiento total de estilos/JS).
- **Aparece ~2,8 s después de cargar** (tras la intro), **una vez por sesión** (`sessionStorage`, clave `promoPadre2026`).
- Se cierra con el botón **×**, **clic fuera** o tecla **Esc**.
- CTA: "Escribir PAPÁ al DM" → `https://ig.me/m/legalfam.cl`.
- Para volver a verlo en pruebas: ventana incógnito, o F12 → Application → Session Storage → borrar `promoPadre2026`.

---

## 5. Secciones (orden actual)

Hero (video) → Barra de confianza → Nosotros → **Manifiesto** → Galería "Así trabajamos" →
Áreas de Práctica (6) → Asesorías ($40.000 / $70.000) → Equipo (10) → Proceso (5 pasos) →
Academia (6 cursos) → Ecosistema/Servicios → Medios & Casos → Mentoría abogados ($150.000) →
Testimonios → FAQ → Contacto + Footer. Reserva vía modal de AgendaPro; WhatsApp flotante; pop-up Día del Padre.

---

## 6. Imágenes integradas (reales, optimizadas)

Todas las fotos originales pesaban entre 6 y 25 MB; se redimensionaron y comprimieron
(JPEG q86–92, lado máx. 900–1920 px según uso). Originales preservados en `_originales/`.

**Equipo (10/10 con foto real):** Bryan, Nataly, Sara, Catalina, Rocío, Ilin, Darien, Valentina, Astrid, Florencia.

**Otras:**
- Hero poster: equipo frente al edificio (`hero-team.jpg`).
- Nosotros: retrato de Bryan Véliz (`nosotros.jpg`).
- Logo nav + favicon: `logo-legalfam.png`. Intro: `LEGALFAM.png`.
- Galería "Así trabajamos" (6/6): nuestro equipo, reunión de causas, en medios·TVN, conferencias·UC, análisis de causas, preparación.
- Medios & Casos: panel de prensa (`g-medios.jpg`), frontis de tribunales (`g-tribunal.jpg`).

> Las identidades de los retratos individuales fueron asignadas por el cliente; no se
> adivinó ningún nombre.

---

## 7. Enlaces externos clave

| Dónde | URL |
|---|---|
| Reservas (modal AgendaPro) | `https://legalfam.site.agendapro.com/cl/sucursal/401275` |
| Academia | `https://academia.legalfam.cl` |
| WhatsApp | `https://wa.me/56985999051` |
| Instagram | `https://instagram.com/abogadobryanveliz` |
| Google Reviews | `https://g.page/r/CdbcyyKz5dzEEBM/review` |
| Medios · "Echaba de menos el olor de mi hija" | `https://www.youtube.com/watch?v=v9ojtQ4_bJs` |
| Medios · 24 Horas (suspensión alumno La Serena) | `https://www.24horas.cl/regiones/zona-norte/coquimbo/polemica-en-la-serena-suspenden-a-alumno-por-amenaza-y-familia-acusa` |
| Pop-up Día del Padre (DM) | `https://ig.me/m/legalfam.cl` |

Datos de contacto: contacto@legalfam.cl · +56 9 8599 9051 · Pedro Pablo Muñoz 350, La Serena.

---

## 8. Pendientes / opcionales

- **Logos de medios** del marquee siguen en texto (*24 Horas TVN, Diario El Día…*); se pueden reemplazar por imágenes oficiales.
- **Galería extendida**: hay fotos en reserva (`_originales/estudio`) muy buenas — equipo unido / manos al centro (`DSC09785`), escenas de asesoría (`DSC09826/27/31`), Bryan en congreso (`DSC07062`) — por si se quiere enriquecer alguna sección.
- **SEO**: registrar el sitio en Google Search Console y subir un `sitemap.xml`.
- **Pop-up Día del Padre**: hoy se muestra 1 vez por sesión; se puede cambiar a "cada carga" o ajustar el tiempo de aparición. Recordar **retirarlo o despublicarlo después del 21 de junio de 2026**.
- Confirmar que el dominio final sea `www.legalfam.cl` y actualizar `og:url`, `canonical`, `og:image` si cambia.

---

## 9. Cómo desplegar

### A) Vercel (recomendado para revisión rápida)
1. [vercel.com/new](https://vercel.com/new) → importar el repo de GitHub (o arrastrar la carpeta descomprimida).
2. **Framework Preset:** `Other`. **Build Command** y **Output Directory:** vacíos (es estático).
3. Deploy → entrega una URL pública.

### B) GitHub (por web)
1. En el repo → **Add file → Upload files**.
2. Abrir `legalfam-PARA-SUBIR`, seleccionar todo (`Ctrl+A`) y **arrastrar**.
3. Esperar a que procese (debe verse `assets/img` y `assets/team`), escribir mensaje y **Commit changes**.

### Mantener el repo y el ZIP sincronizados
Tras cualquier cambio en el proyecto, se regenera el paquete con:
- `Compress-Archive` de `index.html`, `giftcard.html`, `README.md`, `.gitignore`, `assets` → `legalfam-web-2026.zip`.
- Se vuelve a extraer en `legalfam-PARA-SUBIR` (limpio).

---

## 10. Historial de cambios (git)

Commits principales (rama `main`), del más antiguo al más reciente:

1. Sitio web Legalfam 2026 — landing one-page (base + diseño de autor).
2. Agrega video de fondo (`portadaweb.mp4`) en el hero con poster de respaldo.
3. Reemplaza logo del nav y favicon por LOGO LEGALFAM.
4. Agrega foto real de Bryan Véliz (equipo).
5. Usa foto de Bryan Véliz en sección Nosotros con encuadre al rostro.
6. Agrega fotos reales de 6 integrantes del equipo (optimizadas) y ajusta encuadre.
7. Agrega foto real de Nataly Delgado.
8. Agrega foto real "Nuestro Equipo" en la galería (22 MB → 279 KB).
9. Agrega fotos de galería: análisis, reunión y preparación (optimizadas).
10. Agrega foto "Conferencias UC".
11. Usa imagen `LEGALFAM.png` en la pantalla de carga (intro).
12. Limpia repo: mueve imágenes originales pesadas a `_originales` (ignorado).
13. Curaduría de fotos reales: hero poster, galería "En medios" y tarjetas Medios/Casos.
14. Agrega fotos reales de Catalina Retamal y Rocío Algueda (equipo).
15. Actualiza enlaces de Medios (video YouTube + artículo 24horas).
16. Agrega pop-up promocional Día del Padre (modal + iframe) y `giftcard.html`.

> Para ver el historial completo: `git -C "C:\Users\Pablo Miranda\legalfam-web-2026" log --oneline`.

---

## 11. Notas técnicas y de mantenimiento

- **Editar textos/precios:** todo en `index.html`; buscar con Ctrl+F (ej. `40.000`, `56985999051`, `Defendemos lo más importante`).
- **Reemplazar una foto:** dejar la nueva en `assets/img` o `assets/team` con **el mismo nombre de archivo**; no hay que tocar el HTML. Conviene optimizarla (lado máx ~900–1200 px).
- **Cambiar un color:** editar su variable en `:root`.
- **Encuadre de retratos:** controlado con `object-position` (equipo en `center 20%`, Nosotros en `center 22%`).
- **Codificación:** trabajar siempre en **UTF-8** para no reintroducir los caracteres rotos del archivo original.
- El entorno de edición es Windows; las imágenes se procesaron con `System.Drawing` (GDI+) vía PowerShell.
