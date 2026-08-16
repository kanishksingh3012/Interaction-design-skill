# Vanilla HTML/CSS/JS Patterns

No build step, no dependencies. Read `../SKILL.md` first for timing/easing/accessibility principles — this file is implementation only.

## Button microinteraction

```css
.btn {
  min-width: 44px;
  min-height: 44px;
  transition: transform 150ms var(--ease-out, cubic-bezier(0.16,1,0.3,1)),
              box-shadow 150ms var(--ease-out, cubic-bezier(0.16,1,0.3,1));
}
.btn:hover { transform: scale(1.02); }
.btn:active { transform: scale(0.98); }

/* :focus-visible, not :focus — this avoids showing a ring on mouse clicks
   while still showing one for keyboard (Tab) navigation. */
.btn:focus-visible {
  outline: 2px solid #2563eb;
  outline-offset: 2px;
}
```

## Loading states

**Skeleton screen:**

```html
<div class="skeleton" role="status" aria-label="Loading">
  <div class="skeleton-block h-48"></div>
  <div class="skeleton-block h-4 w-3/4 mt-4"></div>
  <div class="skeleton-block h-4 w-1/2 mt-2"></div>
</div>
```

```css
.skeleton-block { background: #e5e7eb; border-radius: 8px; }
.skeleton { animation: pulse 2s ease-in-out infinite; }
@keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.5; } }
```

**Progress bar:**

```html
<div class="progress-track" role="progressbar" aria-valuenow="60" aria-valuemin="0" aria-valuemax="100">
  <div class="progress-fill" style="width: 60%"></div>
</div>
```

```css
.progress-track { height: 8px; background: #e5e7eb; border-radius: 999px; overflow: hidden; }
.progress-fill { height: 100%; background: #2563eb; transition: width 300ms ease-out; }
```

Update `aria-valuenow` and `style.width` together whenever progress changes — they must stay in sync since one is visual and the other is what screen readers announce.

## Toggle

```html
<button class="toggle" role="switch" aria-checked="false" aria-label="Enable notifications">
  <span class="toggle-thumb"></span>
</button>
```

```css
.toggle {
  position: relative; width: 48px; height: 24px; border-radius: 999px;
  background: #d1d5db; transition: background-color 200ms ease-out; min-height: 24px;
}
.toggle[aria-checked="true"] { background: #2563eb; }
.toggle:focus-visible { outline: 2px solid #2563eb; outline-offset: 2px; }
.toggle-thumb {
  position: absolute; top: 2px; left: 2px; width: 20px; height: 20px;
  border-radius: 50%; background: white; box-shadow: 0 1px 3px rgba(0,0,0,0.2);
  transition: transform 200ms cubic-bezier(0.34, 1.56, 0.64, 1); /* spring-like overshoot */
}
.toggle[aria-checked="true"] .toggle-thumb { transform: translateX(24px); }
```

```js
document.querySelectorAll('.toggle').forEach((btn) => {
  btn.addEventListener('click', () => {
    const isChecked = btn.getAttribute('aria-checked') === 'true';
    btn.setAttribute('aria-checked', String(!isChecked));
  });
});
```

## Page / view transitions

Use the native View Transitions API where supported (progressive enhancement — it's a no-op elsewhere). Moving focus after the DOM updates is required, not optional — without it, keyboard and screen-reader users keep focus on a now-gone element with no indication anything happened (WCAG 2.4.3):

```js
function navigateWithTransition(updateDOM, newHeadingSelector = 'h1') {
  const afterUpdate = () => {
    // Move focus to the new page's heading on every route change.
    const heading = document.querySelector(newHeadingSelector);
    if (heading) {
      heading.setAttribute('tabindex', '-1'); // focusable via script, not via Tab
      heading.focus();
    }
  };

  if (!document.startViewTransition || matchMedia('(prefers-reduced-motion: reduce)').matches) {
    updateDOM();
    afterUpdate();
    return;
  }
  document.startViewTransition(updateDOM).finished.then(afterUpdate);
}
```

```css
::view-transition-old(root) { animation: fadeOut 300ms ease-in both; }
::view-transition-new(root) { animation: fadeIn 300ms ease-out both; }
@keyframes fadeOut { to { opacity: 0; transform: translateY(-20px); } }
@keyframes fadeIn { from { opacity: 0; transform: translateY(20px); } }
```

Fallback for a single element transition without the API:

```css
.page { animation: fadeIn 300ms ease-out; }
```

## Ripple feedback on click

```js
function addRipple(e) {
  const btn = e.currentTarget;
  const rect = btn.getBoundingClientRect();
  const ripple = document.createElement('span');
  ripple.className = 'ripple';
  ripple.style.left = `${e.clientX - rect.left}px`;
  ripple.style.top = `${e.clientY - rect.top}px`;
  btn.appendChild(ripple);
  ripple.addEventListener('animationend', () => ripple.remove());
}
document.querySelectorAll('.btn-ripple').forEach((btn) => btn.addEventListener('click', addRipple));
```

```css
.btn-ripple { position: relative; overflow: hidden; }
.ripple {
  position: absolute; width: 100px; height: 100px; margin: -50px;
  border-radius: 50%; background: rgba(255,255,255,0.3);
  animation: ripple 600ms ease-out;
  pointer-events: none;
}
@keyframes ripple { to { transform: scale(4); opacity: 0; } }
```

## Toast / notification system

The part most implementations skip: without `aria-live`, a screen reader never learns a toast appeared.

```html
<!-- Static container, present once in the page -->
<div id="toast-region" aria-live="polite" aria-atomic="false" class="toast-region"></div>
```

```js
function showToast(message, variant = 'info', duration = 4000) {
  const region = document.getElementById('toast-region');
  const toast = document.createElement('div');
  toast.className = `toast toast-${variant}`;
  toast.setAttribute('role', variant === 'error' ? 'alert' : 'status');
  toast.textContent = message;
  region.appendChild(toast);

  requestAnimationFrame(() => toast.classList.add('toast-in'));
  setTimeout(() => {
    toast.classList.remove('toast-in');
    toast.addEventListener('transitionend', () => toast.remove(), { once: true });
  }, duration);
}
```

```css
.toast-region {
  position: fixed; bottom: 16px; right: 16px;
  display: flex; flex-direction: column; gap: 8px; z-index: 50;
}
.toast {
  padding: 12px 16px; border-radius: 8px; color: white;
  min-width: 240px; max-width: 360px; overflow-wrap: break-word;
  background: #111827; box-shadow: 0 8px 20px rgba(0,0,0,0.15);
  opacity: 0; transform: translateY(12px) scale(0.96);
  transition: opacity 250ms ease-out, transform 250ms cubic-bezier(0.34,1.56,0.64,1);
}
.toast-error { background: #dc2626; }
.toast-in { opacity: 1; transform: translateY(0) scale(1); }
```

Errors use `role="alert"` (announces immediately, interrupts); routine confirmations use `role="status"` (announces politely, waits its turn).

## Drag-and-drop (reorderable list)

Native HTML5 drag-and-drop, with a keyboard fallback — drag-only reordering excludes anyone who can't perform the gesture:

```html
<ul id="sortable-list">
  <li draggable="true" tabindex="0">
    Item A
    <button class="move-up" aria-label="Move up">↑</button>
    <button class="move-down" aria-label="Move down">↓</button>
  </li>
  <!-- ... -->
</ul>
```

```js
const list = document.getElementById('sortable-list');
let dragEl = null;

list.addEventListener('dragstart', (e) => { dragEl = e.target; e.target.classList.add('dragging'); });
list.addEventListener('dragend', (e) => e.target.classList.remove('dragging'));

list.addEventListener('dragover', (e) => {
  e.preventDefault();
  const after = [...list.querySelectorAll('li:not(.dragging)')].find(
    (li) => e.clientY < li.getBoundingClientRect().top + li.getBoundingClientRect().height / 2
  );
  list.insertBefore(dragEl, after || null);
});

// Keyboard equivalent — required, not optional, if drag is the primary interaction
list.querySelectorAll('.move-up').forEach((btn) => btn.addEventListener('click', (e) => {
  const li = e.target.closest('li');
  if (li.previousElementSibling) list.insertBefore(li, li.previousElementSibling);
}));
list.querySelectorAll('.move-down').forEach((btn) => btn.addEventListener('click', (e) => {
  const li = e.target.closest('li');
  if (li.nextElementSibling) list.insertBefore(li.nextElementSibling, li);
}));
```

```css
#sortable-list li { min-height: 44px; cursor: grab; }
#sortable-list li:active { cursor: grabbing; }
#sortable-list li.dragging { opacity: 0.5; }
```

## Swipe-to-dismiss

Swipe alone excludes anyone who can't perform the gesture and is undiscoverable without a visual hint — the dismiss button in the markup below is required, not decorative:

```html
<div class="swipe-card">
  <div class="swipe-card-content">…</div>
  <button class="swipe-dismiss" aria-label="Dismiss">✕</button>
</div>
```

```js
function makeSwipeable(el, onDismiss, threshold = 100) {
  let startX = 0, currentX = 0, dragging = false;

  el.addEventListener('touchstart', (e) => { startX = e.touches[0].clientX; dragging = true; });
  el.addEventListener('touchmove', (e) => {
    if (!dragging) return;
    currentX = e.touches[0].clientX - startX;
    el.style.transform = `translateX(${currentX}px)`;
  });
  el.addEventListener('touchend', () => {
    dragging = false;
    if (Math.abs(currentX) > threshold) {
      onDismiss();
    } else {
      el.style.transition = 'transform 200ms ease-out';
      el.style.transform = 'translateX(0)';
      el.addEventListener('transitionend', () => { el.style.transition = ''; }, { once: true });
    }
    currentX = 0;
  });

  el.querySelector('.swipe-dismiss').addEventListener('click', onDismiss);
}
```

```css
.swipe-dismiss { position: absolute; top: 8px; right: 8px; min-width: 44px; min-height: 44px; }
```

## Long-press

For deliberate hold-to-confirm actions ("hold to delete"). Pair with a visible progress indicator — an invisible timer is undiscoverable and unconfirmable — and a keyboard equivalent, since pointer-only handlers make the action unreachable without a mouse or touch:

```html
<button class="long-press-btn" aria-label="Hold to delete">
  <span class="long-press-fill"></span>
  <span class="long-press-label">Hold to delete</span>
</button>
```

```js
function makeLongPress(btn, onConfirm, holdDuration = 800) {
  const fill = btn.querySelector('.long-press-fill');
  let timeoutId = null;

  const start = () => {
    fill.style.transition = `transform ${holdDuration}ms linear`;
    fill.style.transform = 'scaleX(1)';
    timeoutId = setTimeout(onConfirm, holdDuration);
  };
  const cancel = () => {
    clearTimeout(timeoutId);
    fill.style.transition = 'none';
    fill.style.transform = 'scaleX(0)';
  };

  btn.addEventListener('pointerdown', start);
  btn.addEventListener('pointerup', cancel);
  btn.addEventListener('pointerleave', cancel);
  btn.addEventListener('pointercancel', cancel); // system-interrupted press (notification, app switch) fires this, not pointerup
  // Keyboard equivalent — a long-press action that only responds to pointer
  // events is unreachable by keyboard.
  btn.addEventListener('keydown', (e) => { if (e.key === 'Enter' || e.key === ' ') start(); });
  btn.addEventListener('keyup', (e) => { if (e.key === 'Enter' || e.key === ' ') cancel(); });
}
```

```css
.long-press-btn {
  position: relative; overflow: hidden; min-width: 44px; min-height: 44px;
  padding: 8px 16px; border-radius: 8px; background: #dc2626; color: white;
}
.long-press-fill {
  position: absolute; inset: 0; background: #991b1b;
  transform: scaleX(0); transform-origin: left;
}
.long-press-label { position: relative; }
```

## Pinch-to-zoom

Reads raw multi-touch events and applies the result via `transform: scale()`. Pinch has no keyboard equivalent by nature — for anything where zoom is essential (not decorative), also expose +/- buttons that call the same `setScale`:

```html
<div class="pinch-zoom-wrap">
  <img id="zoomable" src="…" alt="…" />
</div>
<button id="zoom-out" aria-label="Zoom out">−</button>
<button id="zoom-in" aria-label="Zoom in">+</button>
```

```js
function makePinchZoomable(img, { minScale = 1, maxScale = 4 } = {}) {
  let scale = 1;
  let lastDistance = null;

  const setScale = (next) => {
    scale = Math.min(maxScale, Math.max(minScale, next));
    img.style.transform = `scale(${scale})`;
  };

  const distance = (touches) => {
    const [a, b] = touches;
    return Math.hypot(a.clientX - b.clientX, a.clientY - b.clientY);
  };

  img.style.touchAction = 'none';
  img.addEventListener('touchmove', (e) => {
    if (e.touches.length !== 2) return;
    e.preventDefault();
    const d = distance(e.touches);
    if (lastDistance != null) setScale(scale * (d / lastDistance));
    lastDistance = d;
  });
  img.addEventListener('touchend', () => { lastDistance = null; });

  // Trackpad pinch fires as wheel + ctrlKey (Mac and most Windows trackpads) —
  // touch events alone miss this input method entirely, so "pinch-to-zoom"
  // silently doesn't work on a laptop trackpad without this.
  img.addEventListener('wheel', (e) => {
    if (!e.ctrlKey) return;
    e.preventDefault();
    setScale(scale * (1 - e.deltaY * 0.01));
  }, { passive: false }); // passive: false is required here or preventDefault is ignored

  document.getElementById('zoom-in')?.addEventListener('click', () => setScale(scale + 0.5));
  document.getElementById('zoom-out')?.addEventListener('click', () => setScale(scale - 0.5));
}
```

## Accessibility baseline (add once, applies everywhere)

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}

/* Minimum comfortable touch target for anything interactive */
button, a, [role="button"], [role="switch"] {
  min-width: 44px;
  min-height: 44px;
}
```
