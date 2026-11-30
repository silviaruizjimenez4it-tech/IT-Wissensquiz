# IT-Pruefungswissen spielerisch testen - Live-Quiz (v6.2)
Ein browserbasiertes, serverloses **Echtzeit-Multiplayer-Quiz** zur spielerischen Vorbereitung auf die IHK-Abschlusspruefungen (**AP1 & AP2**) der IT-Berufe.
**Live-Demo (GitHub Pages):** https://silviaruizjimenez4it-tech.github.io/IT-Wissensquiz/

## Inhaltsverzeichnis
* [Ueber das Projekt](#ueber-das-projekt)
* [Hauptfunktionen](#hauptfunktionen)
* [Abgedeckte Fachrichtungen & Pruefungsbereiche](#abgedeckte-fachrichtungen--pruefungsbereiche)
* [Technologie-Stack & Architektur](#technologie-stack--architektur)
* [Schnellstart & Nutzung](#schnellstart--nutzung)
* [Fragenpool erweitern (Import-Formate)](#fragenpool-erweitern-import-formate)
* [Sicherheit & Datenschutz](#sicherheit--datenschutz)
* [Projektinformationen](#projektinformationen)

## Ueber das Projekt
Die Vorbereitung auf die gestreckte IHK-Abschlusspruefung (Teil 1 und Teil 2) erfordert das sichere Beherrschen zahlreicher Fachthemen. Diese Single-File-Webanwendung ermoeglicht es Dozentinnen, Dozenten und Lerngruppen (bis zu **25 Teilnehmende** gleichzeitig), Pruefungswissen interaktiv im Stil bekannter Live-Quiz-Plattformen zu trainieren - **ohne Backend-Server, ohne Registrierung und ohne Installation**.

## Hauptfunktionen
* **Multiplayer in Echtzeit:** Beitritt per 6-stelliger Raum-PIN oder Direkt-Einladungslink ueber WebRTC (Peer-to-Peer).
* **4 abwechslungsreiche Fragetypen:**
  * **Multiple Choice** (4 Antwortmoeglichkeiten, zufaellig gemischt)
  * **Richtig / Falsch**
  * **Freitext-Eingabe** (inkl. Synonym-Erkennung ueber `|`-Trennung und automatischer Normalisierung, $+15\text{ s}$ Zeitbonus)
  * **Sortieraufgaben** (Schritte in die richtige Reihenfolge bringen, $+10\text{ s}$ Zeitbonus)
* **Mehrdimensionales Filtersystem:** Gezielte Auswahl nach **Fachrichtung**, **Pruefungsbereich (IHK)** und **Unterrichtsthema** sowie Rundenlaengen (10, 15, 25, 50, 100 oder alle gefilterten Fragen).
* **Flexibler Quizmaster-Modus:** Der Host kann selbst als Spieler mitraten oder die Moderation per Klick an einen Teilnehmenden delegieren.
* **Live-Auswertung & Punktesystem:**
  * Geschwindigkeitsabhaengige Punktevergabe:

    $$
    \text{Punkte} = \text{round}\left(500 + 500 \cdot \max\left(0, \, 1 - \frac{\text{Antwortzeit}}{\text{Zeitlimit}}\right)\right)

    $$
  * Balkendiagramm zur Antwortverteilung nach jeder Frage sowie Top-3-Siegerehrung.
* **Persistente Hall of Fame:** Speichert Gesamtpunkte, persoenlichen Rekord und gespielte Runden lokal im Browser (`localStorage`) inklusive JSON-Backup-Export und -Import.
* **Multi-Format-Fragenimport:** Erweiterung des integrierten Basis-Pools (**112 Fragen**) ueber eigene Dateien (`.json`, `.docx`, `.pdf`, `.txt`) mit automatischer Themenklassifizierung und Sicherheitspruefung.

## Abgedeckte Fachrichtungen & Pruefungsbereiche

### Fachrichtungen
| Kuerzel | Fachrichtung |
| ------- | ------------ |
| **FISI** | Fachinformatiker/in fuer Systemintegration |
| **FIAE** | Fachinformatiker/in fuer Anwendungsentwicklung |
| **FIDP** | Fachinformatiker/in fuer Daten- und Prozessanalyse |
| **FIDV** | Fachinformatiker/in fuer Digitale Vernetzung |

### Pruefungsbereiche & Themengebiete
* **Pruefungsbereiche:** `AP1` (Einrichten eines IT-gestuetzten Arbeitsplatzes), `AP2-1` (Fachbereich Teil 1), `AP2-2` (Fachbereich Teil 2), `AP2-3` (WiSo).
* **Themengebiete:** Netzwerke & Protokolle (`NET`), IT-Security & Datenschutz (`SEC`), Systeme, Storage & Cloud (`SYS`), Softwareentwicklung & Datenbanken (`DEV`), Datenanalyse & Prozessmodellierung (`DATA`), Digitale Vernetzung, IoT & OT (`IOT`), Projektmanagement & IT-Service (`PM`), Wirtschaft, Recht & Soziales (`WISO`).

## Technologie-Stack & Architektur
Die Anwendung ist bewusst als **Single-File-Architektur** (`index.html`, ca. 1.568 Zeilen) umgesetzt, sodass sie sowohl ueber GitHub Pages als auch lokal im Browser ausgefuehrt werden kann:
* **Frontend:** HTML5, CSS3 (Responsive Grid/Flexbox, Glassmorphism-UI), Vanilla JavaScript (ES6+)
* **Echtzeit-Kommunikation:** [PeerJS](https://peerjs.com/) (`v1.5.4`) auf Basis von WebRTC DataChannels
* **Clientseitige Dokumenten-Parser:**
  * [Mammoth.js](https://github.com/mwilliamson/mammoth.js) (`v1.8.0`) fuer `.docx`-Dateien
  * [PDF.js](https://mozilla.github.io/pdf.js/) (`v3.11.174`) fuer `.pdf`-Dokumente
* **Persistenz:** Browser `localStorage` & Client-Side JSON-Download/Upload

## Schnellstart & Nutzung

### Option A: Online ueber GitHub Pages (empfohlen)
1. Oeffne https://silviaruizjimenez4it-tech.github.io/IT-Wissensquiz/.
2. **Als Quizmaster:** Klicke auf **„Quiz hosten“**, waehle Fachrichtung, Pruefungsbereich, Thema sowie Rundenlaenge und starte die Lobby. Teile die angezeigte **6-stellige PIN** oder den Einladungslink.
3. **Als Teilnehmende/r:** Klicke auf **„Mitspielen“**, gib die **PIN** und deinen **Nickname** ein.

### Option B: Lokale Ausfuehrung
1. Repository klonen oder `index.html` herunterladen:
git clone https://github.com/silviaruizjimenez4it-tech/IT-Wissensquiz.git

```
2. Die Datei `index.html` in einem modernen Browser (Chrome, Edge, Firefox, Safari) oeffnen. *(Hinweis: Fuer den WebRTC-Verbindungsaufbau und die externen Parser-Bibliotheken ist eine aktive Internetverbindung erforderlich.)*

## Fragenpool erweitern (Import-Formate)
Ueber die Host-Ansicht lassen sich eigene Fragenkataloge (max. 2 MB / max. 500 Fragen pro Import) hinzufuegen. Alle importierten Fragen werden vor der Uebernahme in einer **Vorschau- und Sicherheitspruefung** angezeigt und koennen wahlweise dauerhaft (`localStorage`) oder nur fuer die aktuelle Sitzung geladen werden.

### Beispiel fuer das JSON-Format
```json

[
  {
    "t": "mc",
    "specs": ["FISI"],
    "exam": "AP2-2",
    "topic": "NET",
    "q": "Welcher Port wird standardmaessig fuer RDP (Remote Desktop) genutzt?",
    "a": "3389",
    "o": ["3389", "22", "445", "5900"]
  },

  {
    "t": "tf",
    "specs": ["FIAE"],
    "exam": "AP2-1",
    "topic": "DEV",
    "q": "Ein Interface in Java kann mehrere andere Interfaces erweitern (extends).",
    "a": true
  },

  {
    "t": "text",
    "specs": ["FIDP"],
    "exam": "AP2-1",
    "topic": "DATA",
    "q": "Wie lautet die Abkuerzung fuer Extract, Transform, Load?",
    "a": ["ETL"]
  },

  {
    "t": "sort",
    "specs": ["ALL"],
    "exam": "AP2-3",
    "topic": "WISO",
    "q": "Sortiere die Schritte des gerichtlichen Mahnverfahrens:",
    "o": [
      "Faelligkeit der Rechnung",
      "Zahlungserinnerung / Mahnung",
      "Mahnbescheid",
      "Vollstreckungsbescheid"
    ]
  }
]
```
*(Hinweis: Bei `.docx`-, `.pdf`- und `.txt`-Dateien erkennt der integrierte Text-Parser automatisch nummerierte Fragen samt Antwortoptionen und markierten Loesungen wie `(richtig)`.)*

## Sicherheit & Datenschutz
* **Privacy by Design:** Es werden keine Spielerdaten, Spielstaende oder Fragen auf einem zentralen Anwendungsserver gespeichert. Spieldaten laufen ausschliesslich direkt zwischen Host und Teilnehmenden ueber verschluesselte WebRTC-Verbindungen (DTLS).
* **Input-Sanitizing & Haertung:** Alle Benutzereingaben und importierten Dateien werden bereinigt (HTML-Tag-Entfernung, Laengenbegrenzung, Whitelist-Pruefung der Metadaten sowie Schutz vor Prototype Pollution), bevor sie gerendert oder gespeichert werden.

## Projektinformationen
* **Version:** `v6.2`

* **Entwickelt von:** Silvia Ruiz Jimenez (Projektleitung, Konzeption, Dokumentation & Qualitaetssicherung) in Zusammenarbeit mit KI-Unterstuetzung (Google Gemini) sowie externem Code-Review (`DC_Coding`, GitHub Issue `#1`).

* **Verwendungszweck:** Ausbildungs- und Pruefungsprojekt zur Unterstuetzung der IHK-Pruefungsvorbereitung in IT-Berufen.
