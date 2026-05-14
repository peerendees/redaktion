# plan.md — LinkedIn-Redaktionsplan (`/linkedin`)

Dieser Plan beschreibt die LinkedIn-spezifische Seite unter `redaktion.berent.ai/linkedin`.
Für CI, Infrastruktur und Dashboard-Startseite siehe `/plan.md` im Root.

---

## Seite: LinkedIn-Redaktionsplan (`/linkedin/index.html`)

### Zweck

Arbeitsseite für die LinkedIn-Content-Erstellung. Enthält alles, was für die
Planung und Erstellung eines Beitrags nötig ist — ohne zwischen Tools springen zu müssen.

### Aufbau

```
┌─────────────────────────────────────────┐
│  HEADER (aus Root übernommen)            │
├─────────────────────────────────────────┤
│  H1: LINKEDIN REDAKTION                 │
├─────────────────────────────────────────┤
│  SECTION: POSITIONIERUNG                 │
│  Kompakte Darstellung der aktuellen      │
│  Positionierung (1 Absatz), damit sie    │
│  bei jeder Planung sichtbar ist.         │
│  Darunter: Kernthemen, Zielgruppe,       │
│  Differenzierung (als Tags/Chips)        │
├─────────────────────────────────────────┤
│  SECTION: WOCHENSTRUKTUR                 │
│  Visuelles Grid der Wochentage mit       │
│  Slot-Zuordnung:                         │
│  Mo: [wird nach Positionierung definiert]│
│  Mi: [wird nach Positionierung definiert]│
│  Fr: [wird nach Positionierung definiert]│
│  Sa/So: Persönlich (1x/Monat)            │
│  REGEL: 1 Beitrag pro Woche MUSS ein    │
│  Karussell (Slideshow) enthalten.        │
│  Beiträge werden ggf. daraufhin          │
│  konzipiert (visuell-getriebener Aufbau).│
│  (Das Grid soll editierbar sein via      │
│   Datenattribute oder Config-Datei)      │
├─────────────────────────────────────────┤
│  SECTION: STILREGELN (Accordion)         │
│  Kompakte Darstellung der wichtigsten    │
│  Regeln, aufklappbar:                    │
│  + Sprachregeln (weshalb, bereits, ...)  │
│  + Formatierung (keine Bold, Emojis etc) │
│  + Hook-Prinzipien (VmW #9, #12 etc.)   │
│  + CTA-Muster                            │
│  + Zeichenzählung (1500-2200)            │
├─────────────────────────────────────────┤
│  SECTION: BRIEFING-TEMPLATE              │
│  Leere Vorlage (kopierbar) für einen     │
│  neuen Beitrag (siehe unten).            │
│  (Als HTML-Block mit Copy-Button)        │
├─────────────────────────────────────────┤
│  SECTION: CHECKLISTE PRO BEITRAG         │
│  Interaktive Checkliste (JS-basiert,     │
│  State in-memory, kein Backend):         │
│  □ Positionierung geprüft               │
│  □ Hook-Varianten erstellt (min. 3)     │
│  □ Hook ausgewählt + bestätigt          │
│  □ Realer Anker identifiziert           │
│  □ Entwurf als MD-Datei erstellt        │
│  □ Zeichenzählung geprüft (wc -c)      │
│  □ Stilregeln geprüft                   │
│  □ Daniela-Abstimmung (falls relevant)  │
│  □ Bild generiert / ausgewählt          │
│  □ Karussell erstellt (falls diese Woche)│
│  □ Dateiname korrekt (YYYYMMDD_LI_...)  │
│  □ 5+ Kommentare auf Ziel-Profilen      │
│  □ Auf LinkedIn gepostet                │
│  □ Kommentare unter Post beantwortet    │
│  □ LinkedIn-URL dokumentiert            │
│  □ Blog-Post erstellt (Blog-Publisher)  │
│  □ Blog-Post deployed                   │
│  □ LinkedIn-Link im Blog nachgetragen   │
├─────────────────────────────────────────┤
│  SECTION: SOPs (Accordion)               │
│  (Details siehe unten)                   │
├─────────────────────────────────────────┤
│  SECTION: KOMMENTAR-STRATEGIE (Accordion)│
│  (Details siehe unten)                   │
├─────────────────────────────────────────┤
│  SECTION: REFERENZEN                     │
│  Schnellzugriff auf Projektwissen:       │
│  + Stilerkenntnisse & Arbeitsregeln      │
│  + VmW 15 Headlines                      │
│  + 20 Goldene Copywriting-Regeln         │
│  + 6 Grundsätze für Content              │
│  + Jasmin-Alić-Methode (1→100 Posts)     │
│  + Algorithmus-Referenzen                │
│  + Bestehende Beiträge (Dateiliste)      │
├─────────────────────────────────────────┤
│  FOOTER                                  │
└─────────────────────────────────────────┘
```

---

## Briefing-Template (kopierbar auf der Seite)

```markdown
## Briefing

### Kontext
- **KW:** 
- **Wochentag:** 
- **Serie:** 
- **Serienlogik:** (Problem / Lösung / Beweis / Persönlich / Autorität)

### Inhalt
- **Thema / Arbeitstitel:** 
- **Realer Anker:** (Quelle: E-Mail, Hedy-Transkript, Pilotenkunde, Erlebnis)
- **Kernaussage in einem Satz:** 
- **Daniela-Beteiligung:** ☐ Ja

### Hook-Varianten
1. 
2. 
3. 

**Ausgewählter Hook:** 

### Format
- **Karussell (Pflicht 1x/Woche):** ☐ Dieser Beitrag
- **Format:** Post / Karussell / Text+Visual

### CTA
- **Typ:** Frage / Handlungsaufforderung / Gesprächseinladung
- **Text:** 

### Bild
- **Konzept:** 
- **Prompt:** 
- **Tool:** 
- **Format:** 1200x627 / 1080x1080

### Blog
- **Veröffentlichung geplant:** Ja / Nein
- **Slug:** 
- **Tags:** 

### Notizen
(Freiraum für Iterationsnotizen, Feedback, Versionshistorie)
```

---

## SOPs

### SOP 1: BEITRAG ERSTELLEN

1. Wochenkonzept prüfen (KW-Thema)
2. Briefing-Template ausfüllen
3. Hook-Varianten in Claude generieren (Projektwissen durchsuchen, bestehende Beiträge als Stilreferenz)
4. Hook auswählen, Feedback geben
5. Vollständigen Entwurf erstellen
6. Zeichenzählung: `bash wc -c`
7. Stilregeln-Check
8. Finale Datei als MD-Artefakt
9. Dateiname: `YYYYMMDD_LI_[Tag]_[Thema]_v[n].md`

### SOP 2: BLOG VERÖFFENTLICHEN

(Referenz: Blog-Publisher Skill)

1. Post identifizieren (Slug)
2. MD-Datei aus Projekt laden
3. HTML generieren (BERENT CI)
4. posts.json aktualisieren
5. Dateien in Hot Folder verschieben: `/Users/kunkel/Entwicklung/projekte/blog-deploy/`
6. Watch-Script pushed automatisch
7. LinkedIn-Link nachtragen

### SOP 3: BILD GENERIEREN

1. Bildkonzept aus Briefing-Template
2. Priorität prüfen:
   - Echtes Foto vorhanden? → bevorzugt
   - Screenshot aus Hedy/Zoom? → gut
   - Infografik/Diagramm nötig? → KI
   - Metaphorisches Bild? → KI
3. Prompt formulieren (falls KI):
   - Szene/Metapher aus dem Beitrag
   - Stil: authentisch, mit Marcus im Bild
   - Format: 1200x627px (LinkedIn) oder 1080x1080px (Karussell)
4. Tool: Flux (persönliche Bilder mit Marcus im Bild), Midjourney/Ideogram für Infografiken/Metaphern
5. BERENT-CI-Farbcheck: Bild darf nicht mit CI kollidieren
6. Dateiname: `YYYYMMDD_LI_img_[Thema].png`
7. Ablage im Projekt / Upload

### SOP 4: WOCHENKONZEPT ERSTELLEN

1. Positionierung als Rahmen
2. Aktuelle Serie identifizieren
3. Serienlogik festlegen (Problem → Lösung → Beweis oder andere Dramaturgie)
4. Reale Anker für die Woche sammeln (Pilotenkunde, Hedy-Transkripte, Community-Impulse, Ereignisse)
5. Recherche: Was ist aktuell relevant in der Nische? (Web Search, van der Blom, Alić)
6. Mo/Mi/Fr/Sa-So-Zuordnung
7. Karussell-Beitrag der Woche festlegen
8. Briefing-Templates pro Tag füllen
9. Übergabedokument als MD erstellen
10. Notion-Redaktionsplan befüllen

---

## Kommentar-Strategie

Inspiriert durch Sabine Auflegers Praxis (KI-Café 13.05.2026):

- **Vor dem Posten:** Mindestens 5 Kommentare auf anderen Profilen schreiben
- **Ziel-Profile:** 15–20 definierte Profile, auf denen regelmäßig kommentiert wird
  (Kunden, Kooperationspartner, Branchenexperten, Community-Mitglieder)
- **Nach dem Posten:** Kommentare unter eigenem Post zeitnah beantworten
- **Posting-Zeitfenster:** 07:37 Uhr (fest, auch bei Vorausplanung)
- **Algorithmus-Signal:** Aktivität vor und nach dem Post signalisiert Engagement

Auf der Seite als Accordion-Block mit editierbarer Liste der Ziel-Profile
(zunächst statische HTML-Liste, später ggf. Notion-verknüpft).

---

## Bild-Strategie

**Bevorzugt für LinkedIn (authentisch, Algorithmus-freundlich):**
- Live-Fotos von Kundensituationen, Workshops, Arbeitsumgebung
- Screenshots aus Zoom-Calls / Hedy-Sessions mit eigener Präsenz
- Eigene Pose/Situation die zum Post-Thema passt

**KI-generiert (ergänzend, nicht primär):**
- Infografiken, Prozessdiagramme, Vergleichsschaubilder
- Karussell-Slides (1080x1080px, BERENT CI)
- Metaphorische Illustrationen wenn kein echtes Foto passt

**Wichtig:** LinkedIn-Algorithmus bevorzugt erkennbar eigene/echte Inhalte
gegenüber stock-artigen KI-Bildern.

---

## Algorithmus-Referenzen

Bei jeder Wochenplanung als Recherche-Schritt prüfen:
- **Richard van der Blom** — LinkedIn Algorithm Report (jährlich, DACH-relevant)
- **Jasmin Alić** — Content-Systematik (1 Thema → 100 Posts)
- **LinkedIn Engineering Blog** — offizielle Algorithmus-Updates

Auf der Seite unter "Referenzen" als Quick-Links hinterlegen.

---

## Notion-Integration

### Redaktionsplan-Datenbank anpassen

Datenbank-ID: `29a31cc6-fd56-8128-ac65-000b6f73fafa`

**Properties behalten:**
- Content (Title) → Beitrags-Arbeitstitel
- Status (Idee → Geplant → In Erstellung → Im Review → Zur Freigabe → Geplant (terminiert) → Veröffentlicht → Archiv)
- Format (Post, Artikel, Grafik, Thread)
- Kanal (LinkedIn, Blog)
- Tags (Multi-Select)
- Veröffentlichung (Datum)
- Deadline (Datum)
- Beschreibung/Outline (Text)
- Ziel/Hook (Text)
- Entwurf/Link (URL)
- Assets (File)

**Properties hinzufügen:**
- KW (Number) — Kalenderwoche
- Wochentag-Slot (Select: Montag, Mittwoch, Freitag, Samstag, Sonntag)
- Serie (Text) — z.B. "Marathon-Serie", "Kanal-Orchestrierung KW18"
- Daniela (Checkbox) — Ja/Nein
- Blog-Status (Select: Nicht geplant, Offen, Veröffentlicht, Link nachgetragen)
- Bild-Status (Select: Nicht geplant, Prompt erstellt, Generiert, Final)
- Karussell (Checkbox) — ob dieser Beitrag das Karussell der Woche ist
- LinkedIn-URL (URL)
- Blog-Slug (Text)
- Realer Anker (Text) — Quelle/Grundlage des Beitrags

**Properties entfernen/ausblenden:**
- Autor, Herausgeber, SEO Titel, SEO Keywords, Nächster Schritt, Zielgruppe

### Notion-Template für neue Einträge

Das Briefing-Template (siehe oben) als Notion-Seitentemplate anlegen,
das bei jedem neuen Eintrag automatisch die Struktur liefert.

---

## Offene Entscheidungen

- [ ] Neue Positionierung: Exakter Wortlaut für die Positionierungs-Sektion
- [ ] Wochenstruktur: Slot-Definitionen an breitere Positionierung anpassen
- [ ] Danielas Rolle: Wird pro Beitrag entschieden (Checkbox)

---

## Abgrenzung: Mitarbeiter-Projekt „Ellen" (separater Chat)

Dieses Dashboard ist die **Grundlage** für das Agenten-System rund um Ellen.

### Ellen — Kontext für den Folge-Chat

**Ellens System-Prompt steht.** Sie ist der LinkedIn-Content-Agent.

**Die fünf Content-Pillars sind definiert:**

1. **Customer Support Experience im Mittelstand** — Praxisberichte, Pilotenkunde, Daniela-Perspektive
2. **AI-Implementierung** — Technische Tiefe, VAaaS/Hedy/BelegChat/Textschmiede als Beweisstücke
3. **Hedy Experience** — Meeting-Transkription, Ambient AI, Workshop-Beiträge
4. **Behind the Scenes (KI-Team-Aufbau)** — Blaupause für Kunden, Dominic von Proeck als Referenzmodell
5. **Branchenbeobachtung** — Algorithmus-Updates, DACH-Trends, Agentic Coding, Community-Impulse

### Was diese plan.md für Ellen liefern muss

- **Posting-Frequenz:** 3 Posts/Woche (Mo, Mi, Fr) + 1 persönlicher Post optional (Sa/So), Karussell 1x/Woche Pflicht
- **Pillar-Rotation:** Zuordnung der 5 Pillars zu Wochentagen (wird im Ellen-Chat definiert)
- **Post-Pipeline:** Notion-Redaktionsplan-DB (ID: `29a31cc6-fd56-8179-b3a1-c0119c1f4ee3`), Ellen greift lesend und schreibend zu
- **Blog-Synchronisation:** Abgleich Notion-DB (Blog-Status) ↔ `posts.json` in `peerendees/blog`
- **Posting-Uhrzeit:** 07:37 Uhr

### Technischer Hinweis

Redaktionsplan lebt in Notion-DB `29a31cc6-fd56-8179-b3a1-c0119c1f4ee3` (wird in diesem Projekt umgebaut).
Separate Recherche-DB für fremde Posts: `22f31cc6-fd56-802d-af4f-c1859d898a69` (bleibt als Inspirationsquelle).
Ellen greift auf die Redaktionsplan-DB zu. Der Orchestrator triggert Ellen bei anstehenden Posting-Terminen.

### Berührungspunkte Dashboard ↔ Ellen

- Ellen liest die SOPs als Handlungsanweisungen
- Ellen folgt den Stilregeln und der Positionierung
- Ellen nutzt das Briefing-Template als Struktur
- Ellen prüft die Checkliste pro Beitrag
- Das Dashboard könnte später als Statusanzeige für Ellens Arbeit dienen
- Die Content-Pillars steuern Ellens Themenauswahl
