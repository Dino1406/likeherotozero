# 🌍 Like Hero To Zero

## Projekt-Beschreibung

Webseite für globale CO₂-Emissionsdaten mit:
- ✅ Öffentliches Frontend (ohne Login)
- ✅ Geschütztes Backend (mit Login für Wissenschaftler:innen)
- ✅ Datenbank mit World Bank CO₂-Daten

## Features (MUST-Anforderungen)

### MUST 1: Öffentliche CO₂-Abfrage
- Bürger:innen können ihr Land auswählen
- Aktuellste CO₂-Emissionsdaten werden angezeigt
- Zeitliche Trends visualisiert (Chart)

### MUST 2: Dateneingabe für Wissenschaftler:innen
- Login für registrierte Nutzer:innen
- Backend-Dashboard für Dateneingabe
- Speicherung neuer CO₂-Messwerte

### COULD: Freigabeprozess
- Redaktionelle Freigabe von Datenänderungen (zukünftige Erweiterung)

## Technologie-Stack

| Komponente | Technologie |
|-----------|------------|
| Backend | Spring Boot 3.x |
| Frontend | Thymeleaf + Bootstrap |
| Datenbank | MySQL 8.0 |
| Build | Maven |
| Versionskontrolle | Git / GitHub |

## Installation (lokal)

### Voraussetzungen
- Java 11+
- Maven 3.6+
- MySQL 8.0+

### Schritt 1: Repository klonen
```bash
git clone https://github.com/Dino1406/like-hero-to-zero.git
cd like-hero-to-zero

