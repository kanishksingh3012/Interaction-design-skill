# React + Framer Motion Patterns

Assumes `framer-motion` is installed. Read `../SKILL.md` first for timing/easing/accessibility principles — this file is implementation only.

## Button microinteraction

```tsx
import { motion } from "framer-motion";

export function InteractiveButton({ children, onClick }) {
  return (
    <motion.button
      onClick={onClick}
      whileHover={{ scale: 1.02 }}
      whileTap={{ scale: 0.98 }}
      whileFocus={{ scale: 1.02 }} // keyboard-focus parity with hover — don't skip this
      transition={{ type: "spring", stiffness: 400, damping: 17 }}
      className="px-4 py-2 bg-blue-600 text-white rounded-lg
                 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600"
    >
      {children}
    </motion.button>
  );
}
```

## Loading states

**Skeleton screens** — preserve layout while loading:

```tsx
function CardSkeleton() {
  return (
    <div className="animate-pulse" role="status" aria-label="Loading">
      <div className="h-48 bg-gray-200 rounded-lg" />
      <div className="mt-4 h-4 bg-gray-200 rounded w-3/4" />
      <div className="mt-2 h-4 bg-gray-200 rounded w-1/2" />
    </div>
  );
}
```

**Progress indicators** — determinate progress:

```tsx
function ProgressBar({ progress }: { progress: number }) {
  return (
    <div
      className="h-2 bg-gray-200 rounded-full overflow-hidden"
      role="progressbar"
      aria-valuenow={progress}
      aria-valuemin={0}
      aria-valuemax={100}
    >
      <motion.div
        className="h-full bg-blue-600"
        initial={{ width: 0 }}
        animate={{ width: `${progress}%` }}
        transition={{ ease: "easeOut" }}
      />
    </div>
  );
}
```

## Toggle

```tsx
function Toggle({ checked, onChange, label }) {
  return (
    <button
      role="switch"
      aria-checked={checked}
      aria-label={label}
      onClick={() => onChange(!checked)}
      className={`relative w-12 h-6 rounded-full transition-colors duration-200
                  focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2
                  ${checked ? "bg-blue-600" : "bg-gray-300"}`}
    >
      <motion.span
        className="absolute top-1 left-1 w-4 h-4 bg-white rounded-full shadow"
        animate={{ x: checked ? 24 : 0 }}
        transition={{ type: "spring", stiffness: 500, damping: 30 }}
      />
    </button>
  );
}
```

## Page transitions

Moving focus after a route change is required, not optional — without it, keyboard and screen-reader users keep their focus on a now-gone element (often the link they just activated), with no indication anything happened. This is WCAG 2.4.3 (Focus Order), not a nice-to-have.

```tsx
import { AnimatePresence, motion } from "framer-motion";
import { useRef, useEffect } from "react";

function PageTransition({ children, routeKey, pageTitle }) {
  const prefersReducedMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  const headingRef = useRef(null);

  useEffect(() => {
    // Move focus to the new page's heading on every route change.
    headingRef.current?.focus();
  }, [routeKey]);

  return (
    <AnimatePresence mode="wait">
      <motion.div
        key={routeKey}
        initial={{ opacity: 0, y: prefersReducedMotion ? 0 : 20 }}
        animate={{ opacity: 1, y: 0 }}
        exit={{ opacity: 0, y: prefersReducedMotion ? 0 : -20 }}
        transition={{ duration: prefersReducedMotion ? 0 : 0.3 }}
      >
        {/* tabIndex={-1}: focusable via script, not via Tab key — correct for a
            programmatic focus target that isn't naturally interactive. */}
        <h1 ref={headingRef} tabIndex={-1} className="outline-none">
          {pageTitle}
        </h1>
        {children}
      </motion.div>
    </AnimatePresence>
  );
}
```

## Ripple feedback on click

```tsx
function RippleButton({ children, onClick }) {
  const [ripples, setRipples] = useState([]);

  const handleClick = (e) => {
    const rect = e.currentTarget.getBoundingClientRect();
    const ripple = { x: e.clientX - rect.left, y: e.clientY - rect.top, id: Date.now() };
    setRipples((prev) => [...prev, ripple]);
    setTimeout(() => setRipples((prev) => prev.filter((r) => r.id !== ripple.id)), 600);
    onClick?.(e);
  };

  return (
    <button onClick={handleClick} className="relative overflow-hidden min-w-11 min-h-11">
      {children}
      {ripples.map((ripple) => (
        <span
          key={ripple.id}
          className="absolute bg-white/30 rounded-full animate-ripple"
          style={{ left: ripple.x, top: ripple.y }}
        />
      ))}
    </button>
  );
}
```

## Toast / notification system

The part most implementations skip: without `aria-live`, a screen reader never learns a toast appeared.

```tsx
import { AnimatePresence, motion } from "framer-motion";
import { useState, useCallback, useRef } from "react";

function useToasts() {
  const [toasts, setToasts] = useState([]);
  const counterRef = useRef(0);

  const push = useCallback((message, variant = "info", duration = 4000) => {
    // Counter, not Date.now() — two toasts pushed in the same millisecond
    // (double-tap, two state updates in one render tick) previously collided
    // on id, causing the wrong toast to be removed or a duplicate React key.
    const id = ++counterRef.current;
    setToasts((prev) => [...prev, { id, message, variant }]);
    setTimeout(() => setToasts((prev) => prev.filter((t) => t.id !== id)), duration);
  }, []);

  return { toasts, push };
}

function ToastStack({ toasts }) {
  return (
    // aria-live is what makes this accessible — the visual stack alone is not enough
    <div
      aria-live="polite"
      aria-atomic="false"
      className="fixed bottom-4 right-4 flex flex-col gap-2 z-50"
    >
      <AnimatePresence>
        {toasts.map((t) => (
          <motion.div
            key={t.id}
            role={t.variant === "error" ? "alert" : "status"}
            initial={{ opacity: 0, y: 12, scale: 0.96 }}
            animate={{ opacity: 1, y: 0, scale: 1 }}
            exit={{ opacity: 0, scale: 0.96 }}
            transition={{ type: "spring", stiffness: 400, damping: 30 }}
            className={`px-4 py-3 rounded-lg shadow-lg text-white min-w-[240px] max-w-sm break-words
                        ${t.variant === "error" ? "bg-red-600" : "bg-gray-900"}`}
          >
            {t.message}
          </motion.div>
        ))}
      </AnimatePresence>
    </div>
  );
}
```

Errors and urgent messages should use `role="alert"` (implicitly `aria-live="assertive"`) so they interrupt; routine confirmations use `role="status"` (`aria-live="polite"`) so they don't.

## Drag-and-drop (reorderable list)

```tsx
import { Reorder } from "framer-motion";
import { useState } from "react";

function ReorderableList({ initialItems }) {
  const [items, setItems] = useState(initialItems);

  const move = (index, direction) => {
    const target = index + direction;
    if (target < 0 || target >= items.length) return;
    const next = [...items];
    [next[index], next[target]] = [next[target], next[index]];
    setItems(next);
  };

  return (
    <Reorder.Group axis="y" values={items} onReorder={setItems} className="space-y-2">
      {items.map((item, index) => (
        <Reorder.Item
          key={item.id}
          value={item}
          className="p-3 bg-white rounded-lg shadow cursor-grab active:cursor-grabbing min-h-11
                     flex items-center justify-between"
          whileDrag={{ scale: 1.03, boxShadow: "0 8px 20px rgba(0,0,0,0.15)" }}
        >
          <span>{item.label}</span>
          {/* Framer's Reorder has no built-in keyboard support — these buttons
              are the actual keyboard path, not a decoration next to drag. */}
          <span className="flex gap-1">
            <button
              onClick={() => move(index, -1)}
              disabled={index === 0}
              aria-label={`Move ${item.label} up`}
              className="min-w-11 min-h-11 disabled:opacity-30
                         focus-visible:outline focus-visible:outline-2 focus-visible:outline-blue-600"
            >
              ↑
            </button>
            <button
              onClick={() => move(index, 1)}
              disabled={index === items.length - 1}
              aria-label={`Move ${item.label} down`}
              className="min-w-11 min-h-11 disabled:opacity-30
                         focus-visible:outline focus-visible:outline-2 focus-visible:outline-blue-600"
            >
              ↓
            </button>
          </span>
        </Reorder.Item>
      ))}
    </Reorder.Group>
  );
}
```

Framer's `Reorder` has no keyboard equivalent out of the box, so the up/down buttons above are the actual keyboard path, not optional polish next to drag.

## Swipe-to-dismiss

Swipe alone excludes anyone who can't perform the gesture (motor impairment, keyboard-only, or simply doesn't discover it — the gesture is invisible until tried). The dismiss button below is required, not decorative:

```tsx
function SwipeCard({ children, onDismiss, label }) {
  return (
    <motion.div
      drag="x"
      dragConstraints={{ left: 0, right: 0 }}
      onDragEnd={(_, info) => {
        if (Math.abs(info.offset.x) > 100) onDismiss();
      }}
      className="relative cursor-grab active:cursor-grabbing"
    >
      {children}
      <button
        onClick={onDismiss}
        aria-label={`Dismiss ${label}`}
        className="absolute top-2 right-2 min-w-11 min-h-11 flex items-center justify-center
                   rounded-full hover:bg-black/5 focus-visible:outline focus-visible:outline-2
                   focus-visible:outline-blue-600"
      >
        ✕
      </button>
    </motion.div>
  );
}
```

## Long-press

For actions that need deliberate hold-to-confirm (e.g. "hold to delete"). Always pair with a visible progress indicator — an invisible timer is undiscoverable and unconfirmable:

```tsx
import { motion, useAnimationControls } from "framer-motion";
import { useRef } from "react";

function LongPressButton({ onConfirm, holdDuration = 800, children }) {
  const controls = useAnimationControls();
  const timeoutRef = useRef(null);

  const start = () => {
    controls.set({ scaleX: 0 });
    controls.start({ scaleX: 1, transition: { duration: holdDuration / 1000, ease: "linear" } });
    timeoutRef.current = setTimeout(onConfirm, holdDuration);
  };

  const cancel = () => {
    clearTimeout(timeoutRef.current);
    controls.stop();
    controls.set({ scaleX: 0 });
  };

  return (
    <button
      onPointerDown={start}
      onPointerUp={cancel}
      onPointerLeave={cancel}
      onPointerCancel={cancel} // system-interrupted press (notification, app switch) fires this, not pointerup
      // Keyboard equivalent: Enter/Space triggers the same hold behavior via
      // onKeyDown/onKeyUp, not just pointer events — a long-press action that
      // only responds to pointer events is unreachable by keyboard.
      onKeyDown={(e) => { if (e.key === "Enter" || e.key === " ") start(); }}
      onKeyUp={(e) => { if (e.key === "Enter" || e.key === " ") cancel(); }}
      className="relative min-w-11 min-h-11 px-4 py-2 overflow-hidden rounded-lg bg-red-600 text-white
                 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2"
    >
      <motion.div
        animate={controls}
        style={{ originX: 0 }}
        className="absolute inset-0 bg-red-800"
      />
      <span className="relative">{children}</span>
    </button>
  );
}
```

## Pinch-to-zoom

Framer Motion has no built-in multi-touch gesture support, so this reads raw touch events and drives a `useMotionValue` directly:

```tsx
import { motion, useMotionValue } from "framer-motion";
import { useRef } from "react";

function PinchZoomImage({ src, alt, minScale = 1, maxScale = 4 }) {
  const scale = useMotionValue(1);
  const lastDistance = useRef(null);

  const getDistance = (touches) => {
    const [a, b] = touches;
    return Math.hypot(a.clientX - b.clientX, a.clientY - b.clientY);
  };

  const onTouchMove = (e) => {
    if (e.touches.length !== 2) return;
    e.preventDefault();
    const distance = getDistance(e.touches);
    if (lastDistance.current != null) {
      const next = scale.get() * (distance / lastDistance.current);
      scale.set(Math.min(maxScale, Math.max(minScale, next)));
    }
    lastDistance.current = distance;
  };

  const onTouchEnd = () => { lastDistance.current = null; };

  // Trackpad pinch fires as wheel + ctrlKey (Mac and most Windows trackpads) —
  // touch events alone miss this input method entirely, so "pinch-to-zoom"
  // silently doesn't work on a laptop trackpad without this.
  // Note: React's synthetic wheel listener is passive by default (since
  // React 17), so preventDefault() here may be ignored by the browser. For a
  // guaranteed prevent, attach a native listener via useEffect + a ref
  // with { passive: false } instead of relying on the onWheel prop.
  const onWheel = (e) => {
    if (!e.ctrlKey) return;
    e.preventDefault();
    const next = scale.get() * (1 - e.deltaY * 0.01);
    scale.set(Math.min(maxScale, Math.max(minScale, next)));
  };

  return (
    // Pinch has no keyboard equivalent by nature — for critical zoom
    // functionality, also expose +/- buttons that adjust `scale` directly.
    <motion.img
      src={src}
      alt={alt}
      style={{ scale, touchAction: "none" }}
      onTouchMove={onTouchMove}
      onTouchEnd={onTouchEnd}
      onWheel={onWheel}
      className="select-none"
    />
  );
}
```

## CSS you'll still need alongside Framer

```css
@keyframes ripple {
  to { transform: scale(4); opacity: 0; }
}
.animate-ripple {
  width: 100px; height: 100px; margin: -50px;
  animation: ripple 0.6s ease-out;
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

Framer Motion respects `prefers-reduced-motion` if you check it in JS (see `PageTransition` above) — it does not auto-disable itself, so components without an explicit check will still animate for users who've asked not to see motion.
