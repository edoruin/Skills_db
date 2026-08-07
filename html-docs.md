---
name: html-docs
description: Genera documentación en HTML para cualquier tipo de proyecto (app, API, librería, script, web, stack de contenedores, sitio estático...), en español con acentos, fusionando dos patrones probados: el patrón ops de servidor (CSS externo con tokens Material Design 3, nav sticky de píldoras, pre oscuro, notas de advertencia) y el patrón de documentación de proyecto (diagramas Mermaid, badges de estado, fichas técnicas, acordeones de librerías). Las secciones se adaptan al tipo real de proyecto; lo de Docker/puertos solo cuando aplique. Úsala cuando el usuario pida "documentación html", "docs html", "crear documento/manual/guía", "documentar el proyecto", "documentar la app/API/librería", "documentar el servidor", "manual de administración", "generar documentación".
---

# Skill: html-docs — Documentación HTML para cualquier proyecto

Patrón unificado que sirve para documentar **cualquier tipo de proyecto**: aplicaciones, APIs, librerías, scripts, webs, stacks de contenedores, sitios estáticos... Nace de la fusión de las dos versiones de documentación HTML existentes en este proyecto:

- **docs/** (patrón ops de servidor): CSS externo compartido, tokens Material Design 3, nav sticky de píldoras, tarjetas de menú, notas `.note.warn`.
- **Documentation/** (patrón de proyecto): HTML autocontenido, diagramas Mermaid, badges de estado, fichas técnicas, `details/summary` para librerías, card-grid con chips de puerto.

Se conserva lo mejor de ambas en **un solo patrón**, sin elección entre ramas, y las secciones se adaptan al tipo real de proyecto: lo específico de servidores (puertos, contenedores, healthcheck) solo se usa cuando el proyecto lo requiere.

## 1. Estructura de Archivos

Entregar siempre esta estructura (los nombres de páginas dependen del tema):

```
<destino>/
├── index.html          # Portada, índice de temas/servicios + arquitectura
├── css/
│   └── styles.css      # Único CSS compartido por todas las páginas (bloque íntegro abajo)
├── tema1.html          # Una página por tema/módulo/servicio/componente
├── tema2.html
└── (servicios/)        # Solo si hay más de ~8 páginas, agrupar subpáginas en subcarpeta
```

Reglas:
- Si el proyecto ya tiene una carpeta de documentación (p. ej. `docs/` o `Documentation/`), trabajar DENTRO de ella y respetar archivos existentes; NO duplicar.
- Toda página referencia `css/styles.css` con ruta relativa correcta (`css/styles.css` o `../css/styles.css` en subcarpetas).
- Una página por tema: no fusionar temas distintos en un solo archivo.

## 2. Design Tokens y CSS (plantilla completa de `css/styles.css`)

[ESTADO_A] Base: paleta MD3 de `docs/css/styles.css` + badges de `Documentation/pendientes.html`. No eliminar ninguna clase; las nuevas páginas usan exclusivamente estas clases.

```css
/* Material Design 3 Theme - Unificado */
:root {
  --color-primary: #003f83;
  --color-on-primary: #ffffff;
  --color-primary-container: #1a56a6;
  --color-on-primary-container: #b7ceff;
  --color-primary-fixed: #d7e2ff;
  --color-primary-fixed-dim: #abc7ff;
  --color-secondary: #af3100;
  --color-on-secondary: #ffffff;
  --color-secondary-container: #fe6332;
  --color-background: #f8f9ff;
  --color-surface: #ffffff;
  --color-outline: #c2c6d3;
  --color-text: #0d1c2f;
  --color-text-muted: #424751;
  --color-success: #2e7d32;
  --color-success-bg: #e8f5e9;
  --color-warning: #862300;
  --color-warning-bg: #ffebee;
  --color-info: #1565c0;
  --color-info-bg: #e3f2fd;
  --radius: 12px;
  --shadow: 0 2px 8px rgba(0, 63, 131, 0.08);
}

* { margin: 0; padding: 0; box-sizing: border-box; }

body {
  font-family: 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  background: var(--color-background);
  color: var(--color-text);
  line-height: 1.6;
}

.docs-header {
  background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-primary-container) 100%);
  color: var(--color-on-primary);
  padding: 28px 24px 20px;
  text-align: center;
}
.docs-header h1 { font-size: 1.6rem; font-weight: 700; letter-spacing: 0.3px; }
.docs-header p { color: var(--color-on-primary-container); font-size: 0.95rem; margin-top: 4px; }

.docs-nav {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  justify-content: center;
  background: var(--color-surface);
  border-bottom: 1px solid var(--color-outline);
  padding: 10px 12px;
  position: sticky;
  top: 0;
  z-index: 10;
  box-shadow: var(--shadow);
}
.docs-nav a {
  text-decoration: none;
  color: var(--color-primary);
  font-size: 0.85rem;
  font-weight: 600;
  padding: 6px 12px;
  border-radius: 999px;
  border: 1px solid transparent;
  transition: all 0.15s ease;
}
.docs-nav a:hover { background: var(--color-primary-fixed); }
.docs-nav a.active { background: var(--color-primary); color: var(--color-on-primary); }

.docs-main { max-width: 1000px; margin: 0 auto; padding: 24px 20px 60px; }

.docs-card {
  background: var(--color-surface);
  border: 1px solid var(--color-outline);
  border-radius: var(--radius);
  padding: 20px 22px;
  margin-bottom: 18px;
  box-shadow: var(--shadow);
}
.docs-card h2 {
  color: var(--color-primary);
  font-size: 1.2rem;
  margin-bottom: 12px;
  padding-bottom: 8px;
  border-bottom: 2px solid var(--color-primary-fixed);
}
.docs-card h3 { color: var(--color-secondary); font-size: 1rem; margin: 14px 0 8px; }
.docs-card p { margin-bottom: 10px; }
.docs-card ul, .docs-card ol { margin: 0 0 10px 20px; }
.docs-card li { margin-bottom: 6px; }

code {
  background: var(--color-primary-fixed);
  color: var(--color-primary);
  padding: 2px 6px;
  border-radius: 6px;
  font-family: 'Cascadia Code', Consolas, monospace;
  font-size: 0.85em;
}

pre {
  background: #0d1c2f;
  color: #e6eeff;
  padding: 14px 16px;
  border-radius: var(--radius);
  overflow-x: auto;
  margin: 10px 0;
  font-family: 'Cascadia Code', Consolas, monospace;
  font-size: 0.82rem;
  line-height: 1.5;
  border: 1px solid rgba(255,255,255,0.08);
}
pre code { background: none; color: inherit; padding: 0; }

table { width: 100%; border-collapse: collapse; margin: 10px 0; font-size: 0.9rem; }
th, td { text-align: left; padding: 8px 12px; border-bottom: 1px solid var(--color-outline); vertical-align: top; }
th { background: var(--color-primary-fixed); color: var(--color-primary); }
tr:nth-child(even) td { background: #f3f6ff; }

.badge {
  display: inline-block;
  padding: 2px 10px;
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  white-space: nowrap;
  color: #fff;
}
.badge.online   { background: var(--color-success); }
.badge.ok       { background: var(--color-success); }
.badge.done     { background: var(--color-success); }
.badge.warning  { background: #e67e22; }
.badge.proceso  { background: #e67e22; }
.badge.pending  { background: #e65100; }
.badge.info     { background: var(--color-info); }
.badge.mejora   { background: var(--color-info); }
.badge.bug      { background: #c0392b; }
.badge.danger   { background: #c0392b; }

.note {
  border-left: 4px solid var(--color-primary);
  background: var(--color-primary-fixed);
  padding: 10px 14px;
  border-radius: 0 var(--radius) var(--radius) 0;
  margin: 12px 0;
  font-size: 0.9rem;
}
.note.warn  { border-color: var(--color-secondary); background: var(--color-warning-bg); }
.note.info  { border-color: var(--color-info); background: var(--color-info-bg); }
.note.ok    { border-color: var(--color-success); background: var(--color-success-bg); }

.docs-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 16px; }

.menu-card {
  display: block;
  background: var(--color-surface);
  border: 1px solid var(--color-outline);
  border-radius: var(--radius);
  padding: 18px 20px;
  text-decoration: none;
  color: var(--color-text);
  box-shadow: var(--shadow);
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}
.menu-card:hover { transform: translateY(-3px); box-shadow: 0 6px 16px rgba(0, 63, 131, 0.15); }
.menu-card h3 { color: var(--color-primary); font-size: 1.05rem; margin-bottom: 6px; }
.menu-card p { font-size: 0.88rem; color: var(--color-text-muted); margin-bottom: 8px; }
.menu-card .port {
  font-family: Consolas, monospace;
  font-size: 0.78rem;
  color: var(--color-secondary);
  background: var(--color-warning-bg);
  padding: 2px 8px;
  border-radius: 6px;
}

.mermaid { background: #fff; padding: 10px; border-radius: 5px; display: flex; justify-content: center; }

details {
  background: #f9f9f9;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
  cursor: pointer;
  margin-bottom: 8px;
}
details[open] { background: #fff; }
summary { font-weight: bold; font-size: 1.05rem; color: var(--color-primary); outline: none; }

.breadcrumb { text-align: center; padding: 10px; font-size: 0.9rem; }
.breadcrumb a { color: #b7ceff; text-decoration: none; }

.docs-footer {
  text-align: center;
  padding: 18px;
  font-size: 0.8rem;
  color: var(--color-text-muted);
  border-top: 1px solid var(--color-outline);
}
.docs-footer a { color: var(--color-primary); }

@media (max-width: 600px) {
  .docs-nav { position: static; }
  .docs-main { padding: 16px 12px 40px; }
}
```

## 3. Plantilla de `index.html` (portada)

El index SIEMPRE incluye, en este orden:

1. **Header hero:** `<header class="docs-header">` con `<h1>` del proyecto/sistema y `<p>` descriptivo.
2. **Nav**: `<nav class="docs-nav">` con enlaces a todas las páginas de la documentación; el enlace del propio index lleva `class="active"`.
3. **Sección Arquitectura** (si el proyecto tiene stack/microservicios): `.docs-card` con `<h2>` y un diagrama **Mermaid** (cargado por CDN) + un bloque `<pre><code>` ASCII alternativo:

```html
<link rel="stylesheet" href="css/styles.css">
<script src="https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.min.js"></script>
<script>mermaid.initialize({startOnLoad:true});</script>
...
<div class="mermaid">
graph TD
    User((Usuario)) --> Frontend[Frontend:3000]
    Frontend --> Gateway[Gateway:4000]
    style Gateway fill:#f96,stroke:#333,stroke-width:2px
</div>
```

4. **Menú de servicios/temas:** `.docs-card` con `.docs-grid` y una `.menu-card` por cada página/tema que exista:

```html
<a class="menu-card" href="mysql.html">
  <h3>MySQL <span class="badge online">Activo</span></h3>
  <p>Base de datos relacional principal. <code>%tema%</code> con <code>%base_de_datos%</code>.</p>
  <span class="port">host:3307</span>
</a>
```

   Badges sugeridos para el estado: `online`/`ok` (operativo), `pending` (no implementado/roadmap), `warning` (en revisión). El chip `.port` es opcional: p. ej. puerto para servidores, versión, ruta o estado para apps/librerías; si no aporta, se omite.
5. **Accesos rápidos** (si hay URLs/puertos/credenciales): `.docs-card` con `<table>` de 3 columnas (Servicio | URL/Acceso | Credenciales) + `.note.warn` con avisos de seguridad.
6. **Footer:** `<footer class="docs-footer">Proyecto - Documentación v1.0 · <a href="pendientes.html">Pendientes</a></footer>`.

## 4. Plantilla de Página de Tema (una por servicio/componente)

Toda página de tema usa la misma base del index (cabecera, `lang="es"`, CSS). Secciones obligatorias en este orden:

1. **Header** igual que index + `<p class="breadcrumb">` con enlace "← Volver al índice" (para subcarpetas: `../index.html`).
2. **Nav** del index (misma lista, `.active` en la página actual).
3. **Descripción general:** `.docs-card` con 2-3 frases de qué es y una lista `ul` con sus responsabilidades clave.
4. **Ficha técnica:** tabla `Propiedad | Valor`. Si el proyecto es un servicio/contenedor: imagen, contenedor, puerto host/interno, red, dependencias, volúmenes, healthcheck, restart. Si es una app/librería/script: lenguaje y versión, framework, entorno de ejecución, dependencias, punto de entrada o comando principal.
5. **Variables de entorno:** tabla `Variable | Propósito` con nombres en `<code>`. Si el proyecto no usa variables de entorno, sustituir por una sección de **Configuración principal** (parámetros, opciones, ficheros de configuración).
6. **Funcionamiento interno:** lista `ol` numerada del flujo de una petición/operación/uso típico, nombrando las funciones/archivos en `<code>`.
7. **Endpoints / operaciones principales:** lista `ul`. Si es una API: rutas en `<code>` y acceso (público, rol...). Si no: operaciones o funciones públicas (CLI, API de la librería, acciones de la app).
8. **Archivos principales** (si aplica): tabla `Archivo | Propósito`.
9. **Librerías / dependencias** (si aplica): `<details><summary>` por servicio con tabla `Librería | Versión | Propósito`.
10. **Pendientes conocidos:** párrafo con badges `.bug`, `.proceso`, `.mejora`, `.done` + enlace a `pendientes.html`.
11. **Comandos útiles:** `<pre><code>` con comandos reales del proyecto: instalación, build, run, test, lint (apps/librerías) o logs, reinicio, shell, healthcheck (servidores).
12. **Troubleshooting:** `ul` con problema → solución.
13. **Footer** con vuelta al índice y a Pendientes.

Las secciones 4-8 son obligatorias en cada tema, **adaptadas al tipo real de proyecto**: si un campo de la ficha técnica no aplica (p. ej. puerto o healthcheck en una librería), se omite — nunca se rellena con valores inventados. Las secciones 9-12 van según haya material.

## 5. Reglas de Contenido y Estilo

- **Idioma:** español con acentos ortográficos ("documentación", "configuración", "Índice"). En HTML `lang="es"`.
- **Vocabulario adaptado:** puertos, contenedores, healthcheck, etc. solo si el proyecto es un servidor/stack Docker; para apps, librerías o scripts usar su terminología real. Omitir una sección antes que rellenarla con valores ficticios.
- **`<code>`** para: rutas, puertos (`:3307`), imágenes (`mysql:8.0`), variables de entorno, verbos de endpoints, nombres de archivos.
- **Enlaces relativos** siempre; nunca rutas absolutas de la máquina en bloques de código de navegación.
- Escapar caracteres especiales dentro de `<code>`/tablas cuando sea necesario (`&gt;`, `&lt;`, `&amp;`).
- Al añadir una página nueva, actualizar **la nav de todas las páginas** y el **índice**.
- URLs públicas (ngrok, dominios) van como `<code>` o enlace `href` real.
- No inventar credenciales; si no se conocen, anotarlas como pendientes con `(ver .env)`.
- Un `<pre>` por bloque de comandos; un solo tema por página.

## 6. Checklist de Validación (antes de entregar)

- [] `<!DOCTYPE html>` + `<html lang="es">` + `<meta charset="UTF-8">` en todas las páginas.
- [] Una página por tema y todas listadas en la nav (con `.active` correcto en cada una).
- [] Todos los enlaces (`href` de nav, menú, breadcrumb, footer) resuelven con rutas relativas.
- [] El CSS está referenciado con la ruta correcta (`css/styles.css` o `../css/styles.css` según nivel).
- [] Mermaid solo en el index (o sección de arquitectura) y con `mermaid.initialize({startOnLoad:true})`.
- [] Índice actualizado al añadir/renombrar páginas.
- [] En español con acentos; sin texto ASCII degradado ("documentacion").
- [] Secciones adaptadas al tipo real de proyecto; sin tablas ni campos ficticios (p. ej. puertos Docker en una app de escritorio).
- [] `pre` oscuro solo para comandos; texto de advertencia respeta `<div class="note warn">`.
