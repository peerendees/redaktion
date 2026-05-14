# plan.md — Redaktions-Dashboard `redaktion.berent.ai`

## Projektübersicht

Ein internes Dashboard für Marcus Kunkel (BERENT.AI), das den gesamten Content-Prozess steuert. Kein öffentliches Tool, sondern ein persönliches Cockpit.

**URL:** `https://redaktion.berent.ai`
**Unterseiten:** Jeder Bereich hat einen eigenen Unterordner mit eigenem `plan.md`:
- `/linkedin` — LinkedIn-Redaktionsplan (Hauptarbeitsbereich)
- Weitere Bereiche vorbereitet (z.B. `/blog-standalone`, `/newsletter`)

---

## Infrastruktur-Setup (manuell, vor dem Coding)

### 1. GitHub-Repo

```
Repo: peerendees/redaktion
Sichtbarkeit: Public
Existiert bereits auf GitHub
```

### 2. Vercel-Projekt erstellen

- Neues Projekt in Vercel (Team: peerendees-projects)
- GitHub-Repo `peerendees/redaktion` verbinden
- Framework: None (statisches HTML/CSS/JS)
- Build Command: leer (oder `node build.js` falls später nötig)
- Output Directory: `.` (Root)

### 3. Cloudflare CNAME

```
Type:   CNAME
Name:   redaktion
Target: cname.vercel-dns.com
Proxy:  DNS only (graue Wolke)
TTL:    Auto
```

### 4. Vercel Domain

In Vercel Dashboard → Project Settings → Domains: `redaktion.berent.ai` hinzufügen.
Warten auf grünes Häkchen (SSL via Let's Encrypt, 1–5 Min).

---

## Tech-Stack

| Komponente      | Technologie                                   |
|-----------------|-----------------------------------------------|
| Frontend        | Statisches HTML/CSS/JS (kein Framework)       |
| Styling         | BERENT CI (siehe unten)                       |
| Hosting         | Vercel (via GitHub auto-deploy)               |
| DNS             | Cloudflare (CNAME → Vercel)                   |
| Daten-Backend   | Notion API (via eingebettete Notion-Datenbank)|
| Schriften       | Lokal gehostet (DSGVO-konform)                |
| Repo            | `peerendees/redaktion`                        |

---

## Seitenstruktur

```
/
├── .cursor/
│   └── rules               ← Cursor-Kontextregeln
├── plan.md                  ← DIESE DATEI (Gesamtprojekt)
├── index.html               ← Dashboard-Startseite
├── linkedin/
│   ├── plan.md              ← LinkedIn-spezifischer Plan
│   └── index.html           ← LinkedIn-Redaktionsplan
├── assets/
│   ├── css/
│   │   └── style.css        ← Globales Stylesheet (BERENT CI)
│   ├── fonts/               ← Lokale Schriftdateien
│   ├── images/              ← Logo, Favicon
│   └── js/
│       └── main.js          ← Interaktivität (Tabs, Accordion, Theme Toggle)
└── vercel.json              ← Clean URLs, Redirects
```

### `vercel.json`

```json
{
  "cleanUrls": true,
  "trailingSlash": false
}
```

---

## BERENT Corporate Identity

### Farben

```css
:root {
  --bg:      #090806;
  --card:    #110e0a;
  --border:  #2a2118;
  --copper:  #B5742A;
  --gold:    #E8C98A;
  --text:    #C4BCB1;
  --muted:   #7A6A58;
  --muted2:  #9a8870;
}
```

### Typografie

- **Headlines:** Bebas Neue (Regular, UPPERCASE, letter-spacing: 0.04em)
- **Body/Fließtext:** Lora (300/400/600, KEIN italic)
- **Code/Labels:** JetBrains Mono (300/400/700)
- **Schriften lokal hosten** unter `/assets/fonts/` — kein Google Fonts CDN

### Plus-Symbol

Das `+` ist das zentrale Markenelement, immer in Gold `#E8C98A`.
Verwenden als Bullet-Ersatz, Trennelement, Navigation.

```css
.plus-mark {
  width: 18px; height: 18px;
  position: relative; flex-shrink: 0;
}
.plus-mark::before,
.plus-mark::after {
  content: '';
  position: absolute;
  background: var(--gold);
  border-radius: 1px;
}
.plus-mark::before { width: 2px; height: 100%; left: 50%; top: 0; transform: translateX(-50%); }
.plus-mark::after  { width: 100%; height: 2px; top: 50%; left: 0; transform: translateY(-50%); }
```

### Header

```html
<header>
  <a href="https://berent.ai" class="nav-brand">
    <img src="/assets/images/logo_farbe_v3.webp" alt="BERENT" height="32">
  </a>
  <nav>
    <a href="/">Dashboard</a>
    <a href="/linkedin/">LinkedIn</a>
  </nav>
  <button class="theme-toggle" aria-label="Farbschema wechseln">
    <svg class="icon-sun" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
      <circle cx="12" cy="12" r="5"/><path d="M12 1v2M12 21v2M4.22 4.22l1.42 1.42M18.36 18.36l1.42 1.42M1 12h2M21 12h2M4.22 19.78l1.42-1.42M18.36 5.64l1.42-1.42"/>
    </svg>
    <svg class="icon-moon hidden" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
      <path d="M21 12.79A9 9 0 1111.21 3 7 7 0 0021 12.79z"/>
    </svg>
  </button>
</header>
```

### Footer (Pflicht)

```html
<footer>
  <div class="footer-brand">
    <div class="plus-mark"></div>
    BERENT
  </div>
  <span>Redaktion · berent.ai</span>
  <div>
    <a href="https://berent.ai/impressum.html">Impressum</a>
    <a href="https://berent.ai">← Zurück zur Hauptseite</a>
  </div>
</footer>
```

### Theme Toggle (Hell-Dunkel-Umschaltung)

Identisch zur Implementierung auf blog.berent.ai und berent.ai.

**Light-Mode CSS-Variablen:**

```css
[data-theme="light"] {
  --bg:      #F5F0E8;
  --card:    #EDE6DA;
  --border:  #D4C9B8;
  --copper:  #B5742A;
  --gold:    #E8C98A;
  --text:    #2A1A08;
  --muted:   #7A6A58;
  --muted2:  #9A8870;
}
```

**Toggle-Button CSS:**

```css
.theme-toggle {
  background: none;
  border: 1px solid var(--border);
  border-radius: 6px;
  padding: 0.375rem;
  cursor: pointer;
  color: var(--muted2);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: border-color 0.2s, color 0.2s;
}
.theme-toggle:hover {
  border-color: var(--copper);
  color: var(--copper);
}
.theme-toggle svg { width: 16px; height: 16px; }
.hidden { display: none; }
```

**Toggle-JavaScript:**

```javascript
const toggle = document.querySelector('.theme-toggle');
const iconSun = toggle.querySelector('.icon-sun');
const iconMoon = toggle.querySelector('.icon-moon');

function setTheme(theme) {
  document.documentElement.setAttribute('data-theme', theme);
  localStorage.setItem('theme', theme);
  iconSun.classList.toggle('hidden', theme === 'light');
  iconMoon.classList.toggle('hidden', theme === 'dark');
}

const saved = localStorage.getItem('theme');
const preferred = saved || (window.matchMedia('(prefers-color-scheme: light)').matches ? 'light' : 'dark');
setTheme(preferred);

toggle.addEventListener('click', () => {
  const current = document.documentElement.getAttribute('data-theme');
  setTheme(current === 'dark' ? 'light' : 'dark');
});
```

### Logo-Dateien

Zentrale Asset-Library: `/Users/kunkel/Entwicklung/projekte/asset-library/brand/icons/`
Kopiere von dort (oder symlinke):
- `logo-farbe.webp` → `assets/images/logo-farbe.webp` (Header, 32px Höhe)
- `favicon-32.png` → `assets/images/favicon-32.png`
- `apple-touch-icon.png` → `assets/images/apple-touch-icon.png`

### Font-Dateien

Zentrale Quelle: `/Users/kunkel/Entwicklung/projekte/blog/assets/fonts/`
(Falls die Fonts künftig ebenfalls in die Asset-Library wandern, Pfad anpassen.)
- `bebas-neue-regular.woff2`
- `lora-300.woff2`
- `lora-400.woff2`
- `lora-600.woff2`
- `jetbrains-mono-400.woff2`

---

## Seite 1: Dashboard-Startseite (`/index.html`)

### Zweck

Zentraler Einstiegspunkt. Zeigt auf einen Blick:
- Aktueller Stand der LinkedIn-Planung (KW + Status)
- Quick-Links zu Notion (Redaktionsplan-DB, PARA-Hub)
- Quick-Links zu Tools (Blog-Publisher, Stilregeln, Projektwissen)
- Offene Aufgaben / nächste Schritte

### Aufbau

```
┌─────────────────────────────────────────┐
│  HEADER (Logo + Nav + Theme Toggle)      │
├─────────────────────────────────────────┤
│  H1: REDAKTION                           │
│  Untertitel: Content-Cockpit BERENT.AI   │
├───────────────┬─────────────────────────┤
│  CARD:        │  CARD:                   │
│  LinkedIn     │  Blog                    │
│  → /linkedin  │  → blog.berent.ai        │
│  Status: KWxx │  Posts: xx veröff.       │
├───────────────┴─────────────────────────┤
│  QUICK-LINKS                             │
│  + Notion Redaktionsplan                 │
│  + Notion PARA-Hub                       │
│  + Stilregeln (Projektwissen)            │
│  + VmW Headlines                         │
│  + Blog-Publisher SOP                    │
│  + Bild-SOP                             │
├─────────────────────────────────────────┤
│  FOOTER                                  │
└─────────────────────────────────────────┘
```

### Quick-Links (konkrete URLs)

| Link | URL |
|------|-----|
| Notion Redaktionsplan | `https://www.notion.so/29a31cc6fd568179b3a1c0119c1f4ee3` |
| Notion PARA-Hub | `https://www.notion.so/33131cc6fd568102b0d7d10557364753` |
| Blog | `https://blog.berent.ai` |
| LinkedIn-Profil | `https://www.linkedin.com/in/marcus-kunkel-berentai` |

---

## Design-Prinzipien

1. **Informationsdichte:** Alles Wichtige auf einen Blick, Details aufklappbar (Accordion)
2. **Kein Login nötig:** Statische Seite, nicht öffentlich beworben
3. **Copy-freundlich:** Templates mit einem Klick kopierbar
4. **Links nach außen:** Notion, Blog, LinkedIn — das Dashboard verlinkt, dupliziert nichts
5. **Responsive:** Auch auf dem iPad nutzbar
6. **Kein JavaScript-Framework:** Vanilla JS reicht
7. **Offline-fähig:** Keine API-Calls im Frontend — alle Inhalte sind statisch im HTML

---

## Umsetzungsreihenfolge

1. Repo klonen, Struktur anlegen
2. Fonts und Logo aus `peerendees/blog` kopieren
3. BERENT CI implementieren (CSS, Fonts, Logo, Footer, Theme Toggle)
4. Dashboard-Startseite bauen (Cards, Quick-Links)
5. LinkedIn-Seite bauen (siehe `linkedin/plan.md`)
6. Responsive-Check (Desktop + iPad)
7. Deploy + Subdomain verifizieren

---

## Was NICHT Teil dieses Projekts ist

- Kein CMS / kein Backend / keine Datenbank
- Keine automatische Notion-Synchronisation im Frontend (das läuft über Claude MCP)
- Keine Bild-Generierung im Dashboard
- Keine Post-Vorschau oder Texteditor (Beiträge werden in Claude erstellt)
- Kein Login / keine Authentifizierung
- Kein KI-Agent (das ist das Mitarbeiter-Projekt „Ellen", separater Chat)
