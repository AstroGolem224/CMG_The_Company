# Mobile Improvements - Superpowers Brainstorming UI

> **Analyse-Datum:** 15. April 2026
> **Betroffene Dateien:**
> - `.claude/skills/brainstorming/scripts/frame-template.html`
> - `.claude/skills/brainstorming/scripts/helper.js`
> - `.claude/skills/brainstorming/scripts/server.cjs`

---

## Zusammenfassung

Das Superpowers Brainstorming UI ist das einzige Web-Frontend im CMG-Repository. Es dient als interaktiver Companion fuer Claude-Agent-Brainstorming-Sessions. Die aktuelle Implementierung hat **grundlegende responsive Ansaetze** (CSS Grid auto-fit, eine Media Query, rem-Einheiten), weist jedoch **erhebliche Luecken bei der Mobile-Optimierung** auf. Dieses Dokument beschreibt **15 konkrete Verbesserungen** mit Prioritaet, betroffener Datei und Codebeispielen.

---

## Verbesserung 1: Viewport Meta Tag hinzufuegen (KRITISCH)

**Datei:** `frame-template.html` (Zeile 3-5)
**Problem:** Der `<head>`-Bereich enthaelt keinen Viewport Meta Tag. Ohne diesen Tag rendert der Mobile-Browser die Seite bei ca. 980px Breite und skaliert herunter - die gesamte Seite erscheint winzig und unleserlich auf dem Smartphone.

**Loesung:**
```html
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Superpowers Brainstorming</title>
```

**Auswirkung:** Ohne dieses Tag sind ALLE anderen Mobile-Optimierungen wirkungslos. Dies ist die wichtigste einzelne Aenderung.

---

## Verbesserung 2: Viewport Meta Tag auch in der Waiting Page (KRITISCH)

**Datei:** `server.cjs` (Zeile 92-99)
**Problem:** Die `WAITING_PAGE`-Konstante im Server hat ebenfalls keinen Viewport Meta Tag. Wenn der Nutzer die Seite auf dem Handy oeffnet bevor ein Screen geladen ist, sieht er eine nicht-responsive Warteseite.

**Loesung:**
```javascript
const WAITING_PAGE = `<!DOCTYPE html>
<html>
<head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Brainstorm Companion</title>
<style>body { font-family: system-ui, sans-serif; padding: 1rem; max-width: 800px; margin: 0 auto; }
h1 { color: #333; font-size: 1.25rem; } p { color: #666; }</style>
</head>
<body><h1>Brainstorm Companion</h1>
<p>Waiting for the agent to push a screen...</p></body></html>`;
```

---

## Verbesserung 3: Pros/Cons Grid auf Mobile stacken

**Datei:** `frame-template.html` (Zeile 172)
**Problem:** Die `.pros-cons`-Klasse verwendet `grid-template-columns: 1fr 1fr` ohne Breakpoint. Auf einem Smartphone (320-390px breit) werden Pro und Contra in zwei extrem schmale Spalten gepresst - der Text wird praktisch unleserlich.

**Loesung:**
```css
.pros-cons { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin: 1rem 0; }
@media (max-width: 600px) {
  .pros-cons { grid-template-columns: 1fr; }
}
```

---

## Verbesserung 4: Touch-Targets vergroessern

**Datei:** `frame-template.html` (Zeilen 107-131)
**Problem:** Die `.option`-Elemente haben `padding: 1rem 1.25rem` und die `.letter`-Badges sind `1.75rem x 1.75rem` (28px). Google empfiehlt mindestens 48x48px fuer Touch-Targets. Nutzer mit groesseren Fingern werden Schwierigkeiten haben, die richtige Option zu treffen.

**Loesung:**
```css
@media (max-width: 600px) {
  .option {
    padding: 1.25rem 1rem;
    min-height: 3rem; /* 48px minimum Touch-Target */
  }
  .option .letter {
    width: 2.5rem;
    height: 2.5rem;
    font-size: 1rem;
  }
  .mock-button {
    padding: 0.75rem 1.25rem;
    font-size: 1rem;
    min-height: 3rem;
  }
}
```

---

## Verbesserung 5: Content-Padding fuer Mobile reduzieren

**Datei:** `frame-template.html` (Zeile 80)
**Problem:** `#claude-content` hat `padding: 2rem` (32px). Auf einem 375px breiten iPhone bleiben nur 311px fuer den Inhalt. Das verschwendet wertvollen Platz auf kleinen Bildschirmen.

**Loesung:**
```css
#claude-content { padding: 2rem; min-height: 100%; }
@media (max-width: 600px) {
  #claude-content { padding: 1rem; }
}
```

---

## Verbesserung 6: Cards-Grid Minimum fuer kleine Screens anpassen

**Datei:** `frame-template.html` (Zeile 134)
**Problem:** `.cards` nutzt `minmax(280px, 1fr)`. Auf Geraeten unter 312px (280px + 2x16px Padding) kommt es zu horizontalem Overflow. Aeltere oder kleinere Smartphones (z.B. iPhone SE mit 320px) sind betroffen.

**Loesung:**
```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(280px, 100%), 1fr));
  gap: 1rem;
}
```

Die `min()`-Funktion stellt sicher, dass Karten nie breiter als der verfuegbare Platz werden.

---

## Verbesserung 7: Sidebar min-width entfernen auf Mobile

**Datei:** `frame-template.html` (Zeile 191)
**Problem:** `.mock-sidebar` hat `min-width: 180px`. In einem Flex-Layout neben `.mock-content` kann die Sidebar auf schmalen Screens mehr als die Haelfte des Platzes beanspruchen oder horizontales Scrollen verursachen.

**Loesung:**
```css
.mock-sidebar { background: var(--bg-tertiary); padding: 1rem; min-width: 180px; }
@media (max-width: 600px) {
  .mock-sidebar {
    min-width: unset;
    width: 100%;
  }
  /* Sidebar und Content untereinander statt nebeneinander */
  .mock-sidebar + .mock-content,
  .mock-content + .mock-sidebar {
    flex-direction: column;
  }
}
```

---

## Verbesserung 8: Mobile-optimierte Schriftgroessen

**Datei:** `frame-template.html` (Zeilen 75-76, 99-103)
**Problem:** Mehrere Schriftgroessen sind zu klein fuer Mobile:
- `.header .status`: 0.7rem (11.2px) - schwer lesbar
- `.label`: 0.7rem (11.2px) - schwer lesbar
- `.indicator-bar span`: 0.75rem (12px) - grenzwertig
- `h2`: 1.5rem ist okay, aber auf kleinen Screens koennte etwas weniger besser passen

Apple Human Interface Guidelines empfehlen mindestens 11pt (ca. 0.75rem) als absolutes Minimum.

**Loesung:**
```css
@media (max-width: 600px) {
  .header h1 { font-size: 0.9rem; }
  .header .status { font-size: 0.8rem; }
  .label { font-size: 0.8rem; }
  .indicator-bar span { font-size: 0.85rem; }
  h2 { font-size: 1.3rem; }
  h3 { font-size: 1rem; }
}
```

---

## Verbesserung 9: Active-States fuer Touch statt nur Hover

**Datei:** `frame-template.html` (Zeilen 118, 143)
**Problem:** Interaktive Elemente haben nur `:hover`-Effekte. Auf Touchscreens gibt es kein Hover - der Nutzer bekommt kein visuelles Feedback beim Antippen. Das fuehlt sich "kaputt" an.

**Loesung:**
```css
/* Bestehend: */
.option:hover { border-color: var(--accent); }
.card:hover { border-color: var(--accent); transform: translateY(-2px); box-shadow: 0 4px 12px rgba(0,0,0,0.1); }

/* Neu hinzufuegen: */
.option:active {
  border-color: var(--accent);
  transform: scale(0.98);
  transition: transform 0.1s ease;
}
.card:active {
  border-color: var(--accent);
  transform: scale(0.97);
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
}

/* Hover nur fuer Nicht-Touch-Geraete: */
@media (hover: hover) {
  .option:hover { border-color: var(--accent); }
  .card:hover { border-color: var(--accent); transform: translateY(-2px); box-shadow: 0 4px 12px rgba(0,0,0,0.1); }
}
```

---

## Verbesserung 10: Safe Area Insets fuer Notch-Geraete

**Datei:** `frame-template.html` (Zeilen 66-96)
**Problem:** Moderne Smartphones (iPhone X+, diverse Android-Geraete) haben Notches, Dynamic Islands oder abgerundete Ecken. Die Header- und Indicator-Bar koennen von diesen Bereichen verdeckt werden.

**Loesung:**
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
```

```css
.header {
  padding: 0.5rem 1.5rem;
  padding-top: max(0.5rem, env(safe-area-inset-top));
  padding-left: max(1.5rem, env(safe-area-inset-left));
  padding-right: max(1.5rem, env(safe-area-inset-right));
}

.indicator-bar {
  padding: 0.5rem 1.5rem;
  padding-bottom: max(0.5rem, env(safe-area-inset-bottom));
}

#claude-content {
  padding-left: max(2rem, env(safe-area-inset-left));
  padding-right: max(2rem, env(safe-area-inset-right));
}
```

---

## Verbesserung 11: Navigation (.mock-nav) fuer Mobile optimieren

**Datei:** `frame-template.html` (Zeile 190)
**Problem:** `.mock-nav` hat `gap: 1.5rem` und eine horizontale Flex-Anordnung. Bei vielen Nav-Elementen auf schmalen Screens kann es zu Overflow kommen. Zudem ist die Schriftgroesse von 0.9rem fuer Touch-Navigation grenzwertig.

**Loesung:**
```css
@media (max-width: 600px) {
  .mock-nav {
    gap: 0.75rem;
    font-size: 0.85rem;
    padding: 0.75rem;
    flex-wrap: wrap;
  }
}
```

---

## Verbesserung 12: Horizontales Scrolling bei .split verhindern

**Datei:** `frame-template.html` (Zeile 168-169)
**Problem:** Der Breakpoint fuer `.split` liegt bei 700px. Zwischen 600px und 700px wird die Zwei-Spalten-Ansicht bereits sehr eng. Zusaetzlich fehlt eine `overflow-x: hidden` Absicherung.

**Loesung:**
```css
.split { display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; overflow-x: hidden; }
@media (max-width: 768px) { .split { grid-template-columns: 1fr; gap: 1rem; } }
```

Der Breakpoint bei 768px (iPad Portrait) ist ein besserer Uebergangspunkt als 700px.

---

## Verbesserung 13: WebSocket-Reconnect fuer instabile Mobile-Verbindungen

**Datei:** `helper.js` (Zeilen 21-23)
**Problem:** Bei Mobile-Nutzung wechselt die Verbindung haeufig (WLAN zu Mobilfunk, Tunnels, schlechter Empfang). Der aktuelle Reconnect wartet pauschal 1 Sekunde. Es fehlt:
- Exponential Backoff (um den Server bei Ausfaellen nicht zu ueberlasten)
- Visuelles Feedback im UI ueber den Verbindungsstatus

**Loesung:**
```javascript
let reconnectDelay = 1000;
const MAX_RECONNECT_DELAY = 30000;

ws.onopen = () => {
  reconnectDelay = 1000; // Reset bei erfolgreicher Verbindung
  eventQueue.forEach(e => ws.send(JSON.stringify(e)));
  eventQueue = [];
  // Status-Update im UI
  const statusEl = document.querySelector('.header .status');
  if (statusEl) statusEl.textContent = 'Connected';
};

ws.onclose = () => {
  const statusEl = document.querySelector('.header .status');
  if (statusEl) statusEl.textContent = 'Reconnecting...';
  setTimeout(connect, reconnectDelay);
  reconnectDelay = Math.min(reconnectDelay * 2, MAX_RECONNECT_DELAY);
};
```

---

## Verbesserung 14: Scroll-Verhalten und Overscroll optimieren

**Datei:** `frame-template.html` (Zeilen 19-20, 79)
**Problem:** `overflow: hidden` auf `html, body` verhindert zwar horizontales Scrollen, aber das Scroll-Verhalten in `.main` hat auf Mobile kein natuerliches Momentum ("Smooth Scrolling"). Zudem fehlt die Kontrolle ueber Overscroll-Effekte (Bounce auf iOS, Pull-to-Refresh auf Android).

**Loesung:**
```css
html, body { height: 100%; overflow: hidden; overscroll-behavior: none; }
.main {
  flex: 1;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch; /* Smooth scroll auf aelteren iOS-Versionen */
  overscroll-behavior-y: contain; /* Verhindert Seiten-Bounce/Pull-to-Refresh */
}
```

---

## Verbesserung 15: Text-Selection und Zoom-Verhalten fuer Mobile

**Datei:** `frame-template.html`
**Problem:** Auf Mobile fuehrt versehentliches Doppeltippen auf Optionen zum Zoomen statt zur Auswahl. Ausserdem kann ungewollte Textselektion beim Scrollen passieren.

**Loesung:**
```css
/* Doppeltipp-Zoom auf interaktiven Elementen verhindern */
.option, .card, .mock-button {
  touch-action: manipulation;
}

/* Ungewollte Selektion auf interaktiven Elementen verhindern */
.option, .card, .indicator-bar {
  -webkit-user-select: none;
  user-select: none;
}

/* Aber Text in Optionen soll kopierbar bleiben */
.option .content p, .card-body p {
  -webkit-user-select: text;
  user-select: text;
}
```

---

## Prioritaets-Matrix

| # | Verbesserung | Prioritaet | Aufwand | Datei |
|---|-------------|-----------|---------|-------|
| 1 | Viewport Meta Tag | KRITISCH | 1 Zeile | frame-template.html |
| 2 | Viewport in Waiting Page | KRITISCH | 1 Zeile | server.cjs |
| 3 | Pros/Cons stacken | HOCH | 3 Zeilen | frame-template.html |
| 4 | Touch-Targets vergroessern | HOCH | 10 Zeilen | frame-template.html |
| 5 | Content-Padding Mobile | HOCH | 3 Zeilen | frame-template.html |
| 6 | Cards-Grid min() | MITTEL | 1 Zeile | frame-template.html |
| 7 | Sidebar min-width | MITTEL | 5 Zeilen | frame-template.html |
| 8 | Schriftgroessen Mobile | MITTEL | 8 Zeilen | frame-template.html |
| 9 | Active-States Touch | HOCH | 12 Zeilen | frame-template.html |
| 10 | Safe Area Insets | MITTEL | 8 Zeilen | frame-template.html |
| 11 | Navigation Mobile | NIEDRIG | 5 Zeilen | frame-template.html |
| 12 | Split Breakpoint | MITTEL | 2 Zeilen | frame-template.html |
| 13 | WS Reconnect Backoff | MITTEL | 10 Zeilen | helper.js |
| 14 | Scroll/Overscroll | MITTEL | 4 Zeilen | frame-template.html |
| 15 | Touch-Action/Selection | MITTEL | 8 Zeilen | frame-template.html |

---

## Empfohlene Umsetzungsreihenfolge

1. **Sofort (5 Minuten):** Verbesserungen 1 + 2 (Viewport Tags) - ohne diese sind alle anderen Aenderungen wirkungslos
2. **Quick Wins (30 Minuten):** Verbesserungen 3, 4, 5, 6 - groesster Impact mit wenig Aufwand
3. **Feinschliff (1 Stunde):** Verbesserungen 7-12 - vollstaendige Mobile-Optimierung
4. **Polish (30 Minuten):** Verbesserungen 13-15 - robuste Mobile-Erfahrung

---

## Test-Checkliste

- [ ] iPhone SE (320px) - kleinstes gaengiges Geraet
- [ ] iPhone 14/15 (390px) - Standard-iPhone
- [ ] iPhone 14/15 Pro Max (430px) - grosses iPhone
- [ ] Samsung Galaxy S23 (360px) - populaeres Android
- [ ] iPad Mini (768px) - Tablet Portrait
- [ ] Chrome DevTools Device Toolbar - schnelles Testen aller Groessen
- [ ] Dark Mode auf allen Geraeten testen
- [ ] Landscape-Orientation testen
- [ ] Mit und ohne Notch/Dynamic Island testen
