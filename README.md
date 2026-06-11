# Legalfam — Sitio Web 2026 · Documento de traspaso

Sitio web oficial de **Legalfam**, estudio jurídico especializado en Derecho de Familia (La Serena, Chile · atención en todo Chile). One-page, sin frameworks ni build, liviano y listo para producción.

**Última actualización:** 8 de junio de 2026

---

## 1. Estructura de archivos

```
legalfam-web-2026/
├── index.html          → TODA la web (HTML + CSS + JS en un solo archivo)
├── README.md           → este documento
└── assets/
    ├── img/            → hero, oficina, logos, fotos de casos/medios
    └── team/           → 10 retratos del equipo (bryan.jpg, nataly.jpg, …)
```

> **Importante:** las imágenes incluidas hoy en `assets/` son **placeholders de marca**
> (azul marino + dorado, cada uno rotulado). Sirven para ver el diseño completo.
> Reemplázalas por las fotos reales **manteniendo el mismo nombre de archivo**
> (ver tabla en la sección 9).

No usa frameworks ni build. Es HTML/CSS/JS puro: se abre directo en el navegador y se publica subiendo la carpeta tal cual.

---

## 2. Cómo publicar (deploy)

Cualquiera de estas opciones sirve (la carpeta completa, con `assets/`):

- **Netlify / Vercel:** arrastrar la carpeta `legalfam-web-2026/` → deploy instantáneo. Luego apuntar el dominio `www.legalfam.cl`.
- **Hosting tradicional (cPanel/FTP):** subir el contenido de la carpeta a `public_html/`.
- **GitHub Pages:** subir el repo y activar Pages.

Antes de publicar, reemplazar en producción `https://www.legalfam.cl/` en las metaetiquetas `og:url`, `canonical` y `og:image` si el dominio final cambia.

---

## 3. Cómo editar lo más común

Todo está en `index.html`. Buscar (Ctrl+F) el texto y editar:

| Quiero cambiar… | Busca… |
|---|---|
| Precio asesoría con equipo | `40.000` |
| Precio asesoría directiva | `70.000` |
| Precio mentoría abogados | `150.000` |
| Teléfono / WhatsApp | `56985999051` |
| Email | `contacto@legalfam.cl` |
| Dirección | `Pedro Pablo Muñoz 350` |
| Instagram / YouTube | `abogadobryanveliz` |
| Link de reservas (AgendaPro) | `agendapro.com/cl/sucursal/401275` |
| Link plataforma cursos | `academia.legalfam.cl` |
| Texto del hero | `Defendemos lo más importante` |

**Agregar/quitar un miembro del equipo:** duplicar o borrar un bloque `<div class="member …">` dentro de `id="teamGrid"`, y poner su foto en `assets/team/`. Actualizar el conteo (`data-count="10"`, "Diez profesionales", "Ver equipo completo (10)").

**Agregar/quitar un área de práctica o un curso:** duplicar un bloque `<div class="area">` o `<div class="course">`.

---

## 4. Sistema de diseño

- **Colores** (definidos como variables al inicio del `<style>`, en `:root`):
  - Azul marino `--ink: #0E1F3C`
  - Dorado `--gold: #C9A24B`
  - Crema `--paper: #F7F4EC`
- **Tipografías:** *Cormorant Garamond* (títulos, serif editorial) + *Outfit* (texto/UI). Se cargan desde Google Fonts.
- **Logo:** `assets/img/logo-navy.png` (circular) y `assets/img/logo-gold.png` (favicon/monograma).

Cambiar un color = editar su variable en `:root` y se actualiza en toda la web.

---

## 5. Efectos / interacciones (en el `<script>` final)

- **Cursor personalizado** con anillo dorado que crece sobre elementos interactivos (solo desktop con mouse).
- Barra de progreso de scroll (dorada, arriba).
- Hero con zoom Ken Burns + parallax + capa "aurora" sutil + indicador de scroll animado.
- Subrayado dorado animado en el título del hero.
- Entrada escalonada de los elementos del hero y línea dorada animada en cada "eyebrow".
- Botones dorados con brillo (sheen) y efecto magnético al pasar el cursor.
- Tarjetas de Áreas, Cursos y Ecosistema con spotlight dorado + leve inclinación 3D.
- Pasos del proceso que se "encienden" al pasar el cursor.
- Marquee (carrusel automático) de logos de medios.
- WhatsApp flotante con pulso; pill flotante "Agenda tu hora" que aparece al bajar.
- Reveal de secciones al entrar en pantalla (IntersectionObserver) + contadores animados.
- Respeta `prefers-reduced-motion` (accesibilidad): desactiva todas las animaciones.

---

## 6. Secciones (orden actual)

Hero → Barra de confianza → Nosotros → Galería día a día → Áreas de Práctica (6) → Asesorías ($40.000 / $70.000) → Equipo (10) → Proceso (5 pasos) → Academia (6 cursos) → **Ecosistema / Servicios** (Mediación·MediarFam, Pericias psicológicas y sociales, Apoyo Psicológico + red de colaboradores) → Medios & Casos → Mentoría abogados ($150.000) → Testimonios → FAQ → Contacto + Footer. Reserva vía modal de AgendaPro; WhatsApp flotante.

**Nota Ecosistema:** los servicios (mediación, pericias, apoyo psicológico) se agendan por AgendaPro (mismo modal). La "Red de Profesionales Colaboradores" muestra los roles (psicóloga·perita, trabajador/a social, psicólogo/a infantil, mediadoras Minjusticia); falta completar nombres/credenciales reales cuando se decidan.

---

## 7. Pendientes / sugerencias

- **Reemplazar los placeholders** de `assets/` por las fotos reales (ver sección 9).
- Verificar que el enlace de Google Reviews (`g.page/r/CdbcyyKz5dzEEBM/review`) sea el correcto del perfil.
- Reemplazar los logos de medios (hoy en texto) por imágenes oficiales si se desea.
- Completar la red de profesionales colaboradores (peritos/mediadoras) si se decide mostrarla.
- Sustituir fotos de casos/medios por miniaturas reales de los reportajes si están disponibles.
- SEO: registrar el sitio en Google Search Console y subir un `sitemap.xml`.

---

## 8. Datos de contacto del estudio

- **Email:** contacto@legalfam.cl
- **Teléfono / WhatsApp:** +56 9 8599 9051
- **Dirección:** Pedro Pablo Muñoz 350, La Serena, Chile
- **Instagram / YouTube:** @abogadobryanveliz
- **Reservas:** AgendaPro · **Cursos:** academia.legalfam.cl

---

## 9. Imágenes requeridas (nombres exactos)

Reemplaza cada placeholder manteniendo **el mismo nombre y, idealmente, una proporción similar**.

### `assets/img/`
| Archivo | Uso | Proporción sugerida |
|---|---|---|
| `logo-navy.png` | Logo en la barra de navegación | cuadrado / circular |
| `logo-gold.png` | Favicon / monograma | cuadrado |
| `hero-team.jpg` | Imagen de fondo del hero | horizontal (≈3:2) |
| `nosotros.jpg` | Foto sección Nosotros | ≈4:3.2 |
| `nosotros-equipo.jpg` | Galería "Reunión de causas" | vertical (3:4) |
| `gal-equipo.jpg` | Galería "Nuestro equipo" | vertical (3:4) |
| `gal-medios.jpg` | Galería "En medios" | vertical (3:4) |
| `gal-conferencia.jpg` | Galería "Conferencias" | vertical (3:4) |
| `gal-reunion.jpg` | Galería "Análisis de causas" | vertical (3:4) |
| `gal-prep.jpg` | Galería "Preparación" | vertical (3:4) |
| `g-medios.jpg` | Caso Dr. Ponce (Medios) | horizontal (≈4:3) |
| `g-tribunal.jpg` | Reportaje 24 Horas (Medios) | horizontal (≈4:3) |

### `assets/team/` (retratos cuadrados ≈1:1.04)
`bryan.jpg` · `nataly.jpg` · `sara.jpg` · `catalina.jpg` · `rocio.jpg` · `ilin.jpg` · `darien.jpg` · `valentina.jpg` · `astrid.jpg` · `florencia.jpg`
