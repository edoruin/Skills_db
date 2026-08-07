---
name: video_scroll
description: Use when the user wants scroll-driven animations in the style of Apple's product pages (MacBook/Air overviews): video scrubbing by scroll, scroll keyframes/timeline, sticky "pin" sections, parallax anchors with lerp, animated gradient text, lazy-loaded media by scroll position. Also use when analyzing or replicating the animation system of apple.com pages or when asked for "scroll-movie", "video scrub", "scrollytelling" or "scroll keyframe" systems. Do not use for plain CSS transitions or scroll-triggered one-shot reveals via IntersectionObserver only.
---

# Video Scroll: sistema de animaciones por scroll estilo Apple

Recrea el "scroll timeline" declarativo de Apple: atributos HTML con keyframes
JSON, anclas (`a0t`, `a0b`, `t`, `b`), interpolación `lerp` sobre el scroll y
un loop `requestAnimationFrame` que aplica solo lo mínimo (transform,
opacity, variables CSS, `currentTime` de video).

## Flujo de trabajo obligatorio

1. **Preguntar el alcance**: qué sección(es) animar y si es demo single-page o integración en un proyecto existente.
2. **Inventariar el HTML de destino** antes de escribir el motor: localizar los elementos a animar, sus contenedores candidatos a ancla, jerarquía y CSS previo.
3. **No usar bibliotecas**: motor vanilla JS, sin dependencias. No incluir GSAP, ScrollTrigger ni AOS. Si el usuario insiste, advertir que rompe el objetivo de portabilidad.
4. **Entregar en 3 piezas**: `video-scroll.js` (motor), HTML con atributos `data-anim-*`, y CSS con las clases `.sticky-container`, `.sticky-element`, `.gradient-text` que complementa el motor.
5. **Verificar localmente** con `npx serve` o abriendo el HTML: comprobar que `prefers-reduced-motion` lo desactiva y que sin JS cae a la imagen final estática (`<noscript>` o `.fallback-frame`).

## El motor: API declarativa

Los elementos declaran sus animaciones en JSON dentro de atributos. Admite hasta 4 keyframe-groups (`data-anim-keyframe-1..4`).

```html
<section data-anchor="hero">
  <p data-anim-keyframe-1='{
    "start": "lerp(0, a0t, a1t)",
    "end":   "lerp(1, a0t, a1t)",
    "opacity": [1, 0],
    "translateY": ["0rem", "-6rem"]
  }'>scrolleame</p>
</section>
```

### Sistema de anclas

| Token | Significado |
|-------|-------------|
| `t`   | top del viewport = `scrollY + vh` |
| `b`   | bottom del viewport = `scrollY` |
| `a<N>t` | top del N-ésimo elemento `[data-anchor]` |
| `a<N>b` | bottom del N-ésimo ancla |

`lerp(x, from, to)` = `from + (to - from) * x`. Las expresiones se evalúan en scroll/resize; el progreso `p = clamp((scrollY - start) / (end - start), 0, 1)`.

### Propiedades soportadas

- `opacity`, `scale`, `rotate`
- `translateX`, `translateY` (px o unidades válidas)
- `filter` (blur) y `backgroundPositionX` (gradiente de texto)
- variables CSS `--var: [v0, v1]` (coordinación entre capas, p. ej. `--ct-chapter-y`)
- `"class": "active"` (toggle de clase, p. ej. `.will-change`)

El engine interpola linealmente entre valores intermedios: `"opacity": [0, 0.6, 1]` con `"progress": [0, 0.4, 1]`.

### Video scrub

```html
<video
  data-anim-video='{"start": "a0t", "end": "a0b", "progress": [0, 1]}'
  muted playsinline preload="none" src="assets/perf.mp4"
></video>
```

El motor asigna `v.currentTime = p * v.duration` en cada frame. `preload="none"` evita descargar hasta llegar; tras el fin, mostrar imagen `.end-frame`/`<noscript>` como fallback.

## Implementación de referencia (`video-scroll.js`)

```js
/* video-scroll.js - Apple-style scroll keyframes + video scrub. Vanilla, sin deps. */
(function () {
  "use strict";
  if (window.__videoScroll) return;
  window.__videoScroll = true;

  var reduce = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  var anims = [];
  var scrollY = 0, vh = 0, anchors = [];
  var rafPending = false;

  function clamp(v, a, b) { return Math.max(a, Math.min(b, v)); }
  function lerp(x, from, to) { return from + (to - from) * x; }
  function easeInOutQuad(t) { return t < 0.5 ? 2 * t * t : 1 - Math.pow(-2 * t + 2, 2) / 2; }
  function toNum(v) { return typeof v === "number" ? v : parseFloat(v) || 0; }

  function getAnchor(i) { return anchors[i] || { top: 0, bottom: 0 }; }

  /* Expresiones: "lerp(0, a0t, a1t)", "a0t - 150vh", "t", "b" */
  function evalExpr(expr) {
    var src = String(expr)
      .replace(/vh\b/g, " * vh / 100")
      .replace(/\bt\b/g, "(scrollY + vh)")
      .replace(/\bb\b/g, "scrollY")
      .replace(/a(\d+)t\b/g, "getAnchor($1).top")
      .replace(/a(\d+)b\b/g, "getAnchor($1).bottom");
    try { return new Function("lerp", "return (" + src + ")")(lerp); }
    catch (e) { return 0; }
  }

  function interp(arr, t) {
    var cp = clamp(t, 0, 1) * (arr.length - 1);
    var i = Math.floor(cp), f = cp - i;
    return toNum(arr[i]) + (toNum(arr[i + 1]) - toNum(arr[i])) * f;
  }

  function progressOf(a) {
    var start = evalExpr(a.start), end = evalExpr(a.end);
    return end === start ? 0 : clamp((scrollY - start) / (end - start), 0, 1);
  }

  function apply(a) {
    var raw = progressOf(a);
    var p = a.ease === false ? raw : easeInOutQuad(raw);

    if (a.video) {
      var v = a.target;
      if (!isFinite(v.duration)) return;
      v.currentTime = p * v.duration;
      return;
    }

    var el = a.target;
    for (var k in a.props) {
      if (k === "start" || k === "end" || k === "ease") continue;
      if (k === "class") {
        el.classList.toggle(a.props[k], raw > 0.02 && raw < 0.98);
        continue;
      }
      var val = interp(a.props[k], p);
      if (k === "opacity") { el.style.opacity = val; continue; }
      if (k === "filter") { el.style.filter = "blur(" + val + "px)"; continue; }
      if (k === "backgroundPositionX") { el.style.backgroundPosition = val + "% 50%"; continue; }
      if (k.indexOf("--") === 0) { el.style.setProperty(k, val + "px"); continue; }
      var t = el.__vt || (el.__vt = { x: 0, y: 0, s: 1, r: 0 });
      if (k === "translateX") t.x = val;
      else if (k === "translateY") t.y = val;
      else if (k === "scale") t.s = val;
      else if (k === "rotate") t.r = val;
      el.style.transform = "translate3d(" + t.x + "px," + t.y + "px,0) scale(" + t.s + ") rotate(" + t.r + "deg)";
      el.style.willChange = (raw > 0.02 && raw < 0.98) ? "transform" : "auto";
    }
  }

  function run() {
    scrollY = window.pageYOffset;
    for (var i = 0; i < anims.length; i++) apply(anims[i]);
  }

  function measure() {
    vh = window.innerHeight;
    scrollY = window.pageYOffset;
    anchors = Array.prototype.map.call(document.querySelectorAll("[data-anchor]"), function (el) {
      var r = el.getBoundingClientRect();
      return { top: r.top + scrollY, bottom: r.top + r.height + scrollY };
    });
  }

  function onScroll() {
    if (reduce) return;
    scrollY = window.pageYOffset;
    if (!rafPending) {
      rafPending = true;
      requestAnimationFrame(function () { rafPending = false; run(); });
    }
  }

  function debounce(fn, ms) {
    var t;
    return function () { clearTimeout(t); t = setTimeout(fn, ms); };
  }

  function init() {
    if (reduce) {
      document.documentElement.classList.add("scroll-reduced");
      return;
    }
    measure();
    [].forEach.call(document.querySelectorAll("[data-anim-keyframe-1], [data-anim-video]"), function (el) {
      var raw = el.getAttribute("data-anim-keyframe-1") || el.getAttribute("data-anim-video");
      var jo, target = el;
      try { jo = JSON.parse(raw); } catch (e) { return; }
      if (el.hasAttribute("data-anim-video") || jo.video) {
        target = el.tagName === "VIDEO" ? el : el.querySelector("video");
        if (!target || jo.video === false) return;
        anims.push({ video: true, target: target, start: jo.start || "a0t", end: jo.end || "a0b" });
        return;
      }
      anims.push({ target: el, props: jo, start: jo.start || "a0t", end: jo.end || "a0b", ease: jo.ease !== false });
    });
    run();
    window.addEventListener("scroll", onScroll, { passive: true });
    window.addEventListener("resize", debounce(function () { measure(); run(); }, 150), { passive: true });
  }

  document.readyState === "complete" ? init() : window.addEventListener("load", init);
})();
```

Nota: si se necesitan `data-anim-keyframe-2..4`, duplicar el selector, acumular props y usar `__vt` compartido entre grupos.

## Reglas de calidad (checklist de entrega)

- [ ] Transform/opacity solamente en hot path; nunca tocar `top/left` en el loop.
- [ ] Pins de sección con `position: sticky` real (`.sticky-container` > `.sticky-element`), no `position: fixed` hijack.
- [ ] `will-change` solo cuando 0.02 < p < 0.98; limpiarlo tras finalizar.
- [ ] `prefers-reduced-motion` desactiva todo (el motor añade `.scroll-reduced` al `<html>` y hace return).
- [ ] Lazy: `preload="none"` en videos; en imágenes, placeholder `data:image/gif;base64` e inyectar `srcset` real al entrar en su área si se pide.
- [ ] A11y: video con `aria-hidden="true"`; la misma información en HTML real (nunca dentro de canvas/imagen).
- [ ] On `resize`: re-medir anclas y re-evaluar (debounce 150ms, sin saltos visuales).
- [ ] Código autoejecutable que espera `load` si el DOM no está completo; listeners pasivos.

## Degradación progresiva

- Sin JS: `<noscript>` con imagen estática final o `.fallback-media`.
- Sin soporte de gradiente en texto (`-webkit-background-clip: text`): caer a color plano (check con `CSS.supports`).
- Sin WebGL/canvas: el motor no depende de WebGL ni observers para el camino crítico.

## Guardar cambios

Antes de cerrar cualquier edición, ejecutar el protocolo de `save-changes` para no romper trabajo previo en el repo. Después de crear o modificar esta skill, recordarle al usuario reiniciar opencode para que la cargue.

## Estilo de entrega al usuario

- Explicación corta de cada "truco": el engine keyframe → cómo se traduce a CSS/video.
- Código vanilla, sin dependencias, copiable.
- Terminar con pregunta concreta: "¿Seguimos con X (scrub, sticky pin, gallery), o integro en tu proyecto?".---
name: video_scroll
description: Use when the user wants scroll-driven animations in the style of Apple's product pages (MacBook/Air overviews): video scrubbing by scroll, scroll keyframes/timeline, sticky "pin" sections, parallax anchors with lerp, animated gradient text, lazy-loaded media by scroll position. Also use when analyzing or replicating the animation system of apple.com pages or when asked for "scroll-movie", "video scrub", "scrollytelling" or "scroll keyframe" systems. Do not use for plain CSS transitions or scroll-triggered one-shot reveals via IntersectionObserver only.
---

# Video Scroll: sistema de animaciones por scroll estilo Apple

Recrea el "scroll timeline" declarativo de Apple: atributos HTML con keyframes
JSON, anclas (`a0t`, `a0b`, `t`, `b`), interpolación `lerp` sobre el scroll y
un loop `requestAnimationFrame` que aplica solo lo mínimo (transform,
opacity, variables CSS, `currentTime` de video).

## Flujo de trabajo obligatorio

1. **Preguntar el alcance**: qué sección(es) animar y si es demo single-page o integración en un proyecto existente.
2. **Inventariar el HTML de destino** antes de escribir el motor: localizar los elementos a animar, sus contenedores candidatos a ancla, jerarquía y CSS previo.
3. **No usar bibliotecas**: motor vanilla JS, sin dependencias. No incluir GSAP, ScrollTrigger ni AOS. Si el usuario insiste, advertir que rompe el objetivo de portabilidad.
4. **Entregar en 3 piezas**: `video-scroll.js` (motor), HTML con atributos `data-anim-*`, y CSS con las clases `.sticky-container`, `.sticky-element`, `.gradient-text` que complementa el motor.
5. **Verificar localmente** con `npx serve` o abriendo el HTML: comprobar que `prefers-reduced-motion` lo desactiva y que sin JS cae a la imagen final estática (`<noscript>` o `.fallback-frame`).

## El motor: API declarativa

Los elementos declaran sus animaciones en JSON dentro de atributos. Admite hasta 4 keyframe-groups (`data-anim-keyframe-1..4`).

```html
<section data-anchor="hero">
  <p data-anim-keyframe-1='{
    "start": "lerp(0, a0t, a1t)",
    "end":   "lerp(1, a0t, a1t)",
    "opacity": [1, 0],
    "translateY": ["0rem", "-6rem"]
  }'>scrolleame</p>
</section>
```

### Sistema de anclas

| Token | Significado |
|-------|-------------|
| `t`   | top del viewport = `scrollY + vh` |
| `b`   | bottom del viewport = `scrollY` |
| `a<N>t` | top del N-ésimo elemento `[data-anchor]` |
| `a<N>b` | bottom del N-ésimo ancla |

`lerp(x, from, to)` = `from + (to - from) * x`. Las expresiones se evalúan en scroll/resize; el progreso `p = clamp((scrollY - start) / (end - start), 0, 1)`.

### Propiedades soportadas

- `opacity`, `scale`, `rotate`
- `translateX`, `translateY` (px o unidades válidas)
- `filter` (blur) y `backgroundPositionX` (gradiente de texto)
- variables CSS `--var: [v0, v1]` (coordinación entre capas, p. ej. `--ct-chapter-y`)
- `"class": "active"` (toggle de clase, p. ej. `.will-change`)

El engine interpola linealmente entre valores intermedios: `"opacity": [0, 0.6, 1]` con `"progress": [0, 0.4, 1]`.

### Video scrub

```html
<video
  data-anim-video='{"start": "a0t", "end": "a0b", "progress": [0, 1]}'
  muted playsinline preload="none" src="assets/perf.mp4"
></video>
```

El motor asigna `v.currentTime = p * v.duration` en cada frame. `preload="none"` evita descargar hasta llegar; tras el fin, mostrar imagen `.end-frame`/`<noscript>` como fallback.

## Implementación de referencia (`video-scroll.js`)

```js
/* video-scroll.js - Apple-style scroll keyframes + video scrub. Vanilla, sin deps. */
(function () {
  "use strict";
  if (window.__videoScroll) return;
  window.__videoScroll = true;

  var reduce = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  var anims = [];
  var scrollY = 0, vh = 0, anchors = [];
  var rafPending = false;

  function clamp(v, a, b) { return Math.max(a, Math.min(b, v)); }
  function lerp(x, from, to) { return from + (to - from) * x; }
  function easeInOutQuad(t) { return t < 0.5 ? 2 * t * t : 1 - Math.pow(-2 * t + 2, 2) / 2; }
  function toNum(v) { return typeof v === "number" ? v : parseFloat(v) || 0; }

  function getAnchor(i) { return anchors[i] || { top: 0, bottom: 0 }; }

  /* Expresiones: "lerp(0, a0t, a1t)", "a0t - 150vh", "t", "b" */
  function evalExpr(expr) {
    var src = String(expr)
      .replace(/vh\b/g, " * vh / 100")
      .replace(/\bt\b/g, "(scrollY + vh)")
      .replace(/\bb\b/g, "scrollY")
      .replace(/a(\d+)t\b/g, "getAnchor($1).top")
      .replace(/a(\d+)b\b/g, "getAnchor($1).bottom");
    try { return new Function("lerp", "return (" + src + ")")(lerp); }
    catch (e) { return 0; }
  }

  function interp(arr, t) {
    var cp = clamp(t, 0, 1) * (arr.length - 1);
    var i = Math.floor(cp), f = cp - i;
    return toNum(arr[i]) + (toNum(arr[i + 1]) - toNum(arr[i])) * f;
  }

  function progressOf(a) {
    var start = evalExpr(a.start), end = evalExpr(a.end);
    return end === start ? 0 : clamp((scrollY - start) / (end - start), 0, 1);
  }

  function apply(a) {
    var raw = progressOf(a);
    var p = a.ease === false ? raw : easeInOutQuad(raw);

    if (a.video) {
      var v = a.target;
      if (!isFinite(v.duration)) return;
      v.currentTime = p * v.duration;
      return;
    }

    var el = a.target;
    for (var k in a.props) {
      if (k === "start" || k === "end" || k === "ease") continue;
      if (k === "class") {
        el.classList.toggle(a.props[k], raw > 0.02 && raw < 0.98);
        continue;
      }
      var val = interp(a.props[k], p);
      if (k === "opacity") { el.style.opacity = val; continue; }
      if (k === "filter") { el.style.filter = "blur(" + val + "px)"; continue; }
      if (k === "backgroundPositionX") { el.style.backgroundPosition = val + "% 50%"; continue; }
      if (k.indexOf("--") === 0) { el.style.setProperty(k, val + "px"); continue; }
      var t = el.__vt || (el.__vt = { x: 0, y: 0, s: 1, r: 0 });
      if (k === "translateX") t.x = val;
      else if (k === "translateY") t.y = val;
      else if (k === "scale") t.s = val;
      else if (k === "rotate") t.r = val;
      el.style.transform = "translate3d(" + t.x + "px," + t.y + "px,0) scale(" + t.s + ") rotate(" + t.r + "deg)";
      el.style.willChange = (raw > 0.02 && raw < 0.98) ? "transform" : "auto";
    }
  }

  function run() {
    scrollY = window.pageYOffset;
    for (var i = 0; i < anims.length; i++) apply(anims[i]);
  }

  function measure() {
    vh = window.innerHeight;
    scrollY = window.pageYOffset;
    anchors = Array.prototype.map.call(document.querySelectorAll("[data-anchor]"), function (el) {
      var r = el.getBoundingClientRect();
      return { top: r.top + scrollY, bottom: r.top + r.height + scrollY };
    });
  }

  function onScroll() {
    if (reduce) return;
    scrollY = window.pageYOffset;
    if (!rafPending) {
      rafPending = true;
      requestAnimationFrame(function () { rafPending = false; run(); });
    }
  }

  function debounce(fn, ms) {
    var t;
    return function () { clearTimeout(t); t = setTimeout(fn, ms); };
  }

  function init() {
    if (reduce) {
      document.documentElement.classList.add("scroll-reduced");
      return;
    }
    measure();
    [].forEach.call(document.querySelectorAll("[data-anim-keyframe-1], [data-anim-video]"), function (el) {
      var raw = el.getAttribute("data-anim-keyframe-1") || el.getAttribute("data-anim-video");
      var jo, target = el;
      try { jo = JSON.parse(raw); } catch (e) { return; }
      if (el.hasAttribute("data-anim-video") || jo.video) {
        target = el.tagName === "VIDEO" ? el : el.querySelector("video");
        if (!target || jo.video === false) return;
        anims.push({ video: true, target: target, start: jo.start || "a0t", end: jo.end || "a0b" });
        return;
      }
      anims.push({ target: el, props: jo, start: jo.start || "a0t", end: jo.end || "a0b", ease: jo.ease !== false });
    });
    run();
    window.addEventListener("scroll", onScroll, { passive: true });
    window.addEventListener("resize", debounce(function () { measure(); run(); }, 150), { passive: true });
  }

  document.readyState === "complete" ? init() : window.addEventListener("load", init);
})();
```

Nota: si se necesitan `data-anim-keyframe-2..4`, duplicar el selector, acumular props y usar `__vt` compartido entre grupos.

## Reglas de calidad (checklist de entrega)

- [ ] Transform/opacity solamente en hot path; nunca tocar `top/left` en el loop.
- [ ] Pins de sección con `position: sticky` real (`.sticky-container` > `.sticky-element`), no `position: fixed` hijack.
- [ ] `will-change` solo cuando 0.02 < p < 0.98; limpiarlo tras finalizar.
- [ ] `prefers-reduced-motion` desactiva todo (el motor añade `.scroll-reduced` al `<html>` y hace return).
- [ ] Lazy: `preload="none"` en videos; en imágenes, placeholder `data:image/gif;base64` e inyectar `srcset` real al entrar en su área si se pide.
- [ ] A11y: video con `aria-hidden="true"`; la misma información en HTML real (nunca dentro de canvas/imagen).
- [ ] On `resize`: re-medir anclas y re-evaluar (debounce 150ms, sin saltos visuales).
- [ ] Código autoejecutable que espera `load` si el DOM no está completo; listeners pasivos.

## Degradación progresiva

- Sin JS: `<noscript>` con imagen estática final o `.fallback-media`.
- Sin soporte de gradiente en texto (`-webkit-background-clip: text`): caer a color plano (check con `CSS.supports`).
- Sin WebGL/canvas: el motor no depende de WebGL ni observers para el camino crítico.

## Guardar cambios

Antes de cerrar cualquier edición, ejecutar el protocolo de `save-changes` para no romper trabajo previo en el repo. Después de crear o modificar esta skill, recordarle al usuario reiniciar opencode para que la cargue.

## Estilo de entrega al usuario

- Explicación corta de cada "truco": el engine keyframe → cómo se traduce a CSS/video.
- Código vanilla, sin dependencias, copiable.
- Terminar con pregunta concreta: "¿Seguimos con X (scrub, sticky pin, gallery), o integro en tu proyecto?".
