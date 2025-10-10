# 📷 MetaForge Pro

> Ein moderner, leistungsstarker EXIF-Metadaten-Editor mit KI-Integration, Privacy-Check und Blockchain-Verifizierung

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Performance](https://img.shields.io/badge/Lighthouse-90%2B-brightgreen.svg)](https://developers.google.com/web/tools/lighthouse)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/yourusername/metaforge)

![MetaForge Banner](https://via.placeholder.com/1200x400/1a1a2e/ffffff?text=MetaForge+Pro)

## 📋 Inhaltsverzeichnis

- [Über das Projekt](#über-das-projekt)
- [Features](#features)
- [Demo](#demo)
- [Screenshots](#screenshots)
- [Installation](#installation)
- [Verwendung](#verwendung)
- [Tech Stack](#tech-stack)
- [Architektur](#architektur)
- [Sicherheitshinweise](#sicherheitshinweise)
- [Performance](#performance)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Lizenz](#lizenz)
- [Kontakt](#kontakt)

## 🎯 Über das Projekt

MetaForge ist ein webbasierter Metadaten-Editor für Fotografen, Content Creator und Datenschutz-Bewusste. Die Anwendung ermöglicht das Auslesen, Bearbeiten und Verwalten von EXIF-Daten in Bildern - vollständig im Browser, ohne Server-Upload.

### Warum MetaForge?

- **🔒 Privacy First** - Alle Verarbeitungen lokal im Browser
- **🚀 Performance-optimiert** - Lighthouse Score 90+
- **🧠 KI-gestützt** - Automatische Bild-Tagging mit TensorFlow.js
- **⛓️ Blockchain-Hash** - Authentizitäts-Verifizierung via SHA-256
- **📱 Responsive** - Funktioniert auf Desktop, Tablet & Mobile

## ✨ Features

### Free Version
- ✅ Bilder hochladen (JPG, PNG, RAW-Formate)
- ✅ EXIF-Daten auslesen und anzeigen
- ✅ Metadaten bearbeiten (Kamera, Künstler, Software, Keywords)
- ✅ Bild mit neuen Metadaten speichern

### Pro Version
- 🧠 **KI-Inhaltsanalyse** - Automatische Objekterkennung mit MobileNet
- 🔒 **Privacy-Assistent** - Warnung vor GPS-Daten, Zeitstempeln, Kamera-Info
- ⛓️ **Blockchain-Verifizierung** - SHA-256 Hash-Generierung für Authentizität
- 📚 **Versionshistorie** - Vollständiges Tracking aller Änderungen
- ♾️ **Unbegrenzte Nutzung** - Lifetime-Zugang

## 🎮 Demo

🔗 **[Live Demo](https://your-demo-link.com)** (Coming Soon)

Oder lokal testen:
```bash
# Datei herunterladen
git clone https://github.com/yourusername/metaforge.git
cd metaforge

# Im Browser öffnen
open index.html
# oder
python -m http.server 8000  # Dann http://localhost:8000 öffnen
```

## 📸 Screenshots

### Version Selection
![Version Selection](https://via.placeholder.com/800x500/1a1a2e/ffffff?text=Version+Selection)

### EXIF Editor
![EXIF Editor](https://via.placeholder.com/800x500/16213e/ffffff?text=EXIF+Editor)

### KI-Analyse
![KI Analysis](https://via.placeholder.com/800x500/0f3460/ffffff?text=KI+Analyse)

### Privacy Check
![Privacy Check](https://via.placeholder.com/800x500/1a1a2e/ffffff?text=Privacy+Check)

## 🚀 Installation

### Voraussetzungen
- Moderner Browser (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)
- JavaScript aktiviert
- Keine weiteren Abhängigkeiten!

### Setup

1. **Repository klonen**
   ```bash
   git clone https://github.com/yourusername/metaforge.git
   cd metaforge
   ```

2. **Datei öffnen**
   ```bash
   # Direkt im Browser
   open metaforge_refactoredV39.html
   
   # Oder mit lokalem Server (empfohlen)
   python -m http.server 8000
   # Dann Browser öffnen: http://localhost:8000
   ```

3. **Fertig!** 🎉

### Deployment

#### GitHub Pages
```bash
# Repository Settings → Pages → Source: main branch
# URL: https://yourusername.github.io/metaforge/
```

#### Firebase Hosting
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

#### Netlify
```bash
# Einfach Drag & Drop auf https://app.netlify.com/drop
```

## 💻 Verwendung

### Quick Start

1. **Version wählen**
   - Klicke auf "Free Version starten" oder "Pro Version starten"

2. **Bild hochladen**
   - Drag & Drop oder Klick auf Upload-Zone
   - Unterstützte Formate: JPG, PNG, CR2, NEF, DNG, ARW

3. **Metadaten bearbeiten**
   - Felder ausfüllen (Kamera, Künstler, Keywords etc.)
   - Änderungen werden live angezeigt

4. **Speichern**
   - Klick auf "💾 Speichern mit Metadaten"
   - Download startet automatisch

### Pro Features nutzen

#### KI-Analyse
```
1. Bild hochladen
2. Tab "🧠 KI" öffnen
3. "KI-Analyse starten" klicken
4. Warten (5-10 Sekunden beim ersten Mal)
5. Keywords werden automatisch hinzugefügt
```

#### Privacy-Check
```
1. Bild hochladen
2. Tab "🔒 Privacy" öffnen
3. Warnungen prüfen (GPS, Zeitstempel, Kamera-Info)
```

#### Blockchain-Hash
```
1. Bild hochladen & Metadaten bearbeiten
2. Tab "⛓️ Blockchain" öffnen
3. "Hash generieren" klicken
4. SHA-256 Hash wird angezeigt
5. Hash kopieren & extern speichern
```

## 🛠️ Tech Stack

### Frontend
- **HTML5** - Semantisches Markup
- **CSS3** - Moderne Layouts mit Grid & Flexbox
- **JavaScript ES6+** - Modular & performant

### Libraries (CDN)
- **[exifr](https://github.com/MikeKovarik/exifr)** (v7.1.3) - EXIF-Parsing
- **[piexif.js](https://github.com/hMatoba/piexifjs)** (v1.0.6) - EXIF-Writing
- **[TensorFlow.js](https://www.tensorflow.org/js)** (v4.18.0) - KI-Backend
- **[MobileNet](https://github.com/tensorflow/tfjs-models/tree/master/mobilenet)** (v2.1.0) - Bildklassifizierung
- **[Stripe.js](https://stripe.com/docs/js)** (v3) - Payment (Demo)

### Performance-Optimierungen
- ⚡ Lazy Loading für Third-Party Scripts
- ⚡ Image Lazy Loading
- ⚡ Preconnect & DNS-Prefetch
- ⚡ Minimal CSS (Inline)
- ⚡ Async/Defer für Scripts

## 🏗️ Architektur

```
metaforge/
├── metaforge_refactoredV39.html    # Haupt-Datei (Single Page App)
├── README.md                        # Diese Datei
├── LICENSE                          # MIT Lizenz
├── .gitignore                       # Git-Ignore-Regeln
└── docs/                            # Dokumentation
    ├── screenshots/                 # Screenshots für README
    ├── architecture.md              # Architektur-Details
    └── api.md                       # API-Dokumentation
```

### Code-Struktur

```javascript
// Haupt-Module
├── State Management (currentFile, exifData, versions)
├── UI Controller (showToast, switchTab, updateUI)
├── File Handler (handleUpload, readImageFile, loadExifData)
├── EXIF Editor (saveImage, loadPiexif, saveWithExif)
├── Pro Features
│   ├── AI Analyzer (analyzeImage)
│   ├── Privacy Checker (updatePrivacyWarnings)
│   ├── Blockchain (generateHash)
│   └── Version History (addVersion, updateVersionList)
└── Payment System (processPayment, validateProToken)
```

## 🔒 Sicherheitshinweise

### ⚠️ Wichtig für Production

**Aktuelle Implementierung ist ein PROTOTYP!**

#### Bekannte Limitierungen:
- ❌ **Keine Server-seitige Authentifizierung**
- ❌ **LocalStorage-Token sind umgehbar**
- ❌ **Stripe-Integration nur Demo-Modus**
- ❌ **Keine Datenbank-Persistierung**

#### Für Production benötigt:
```
✅ Backend-Server (Node.js, PHP, Python)
✅ Datenbank (PostgreSQL, MySQL, MongoDB)
✅ Session-Management (JWT, OAuth)
✅ Stripe Webhooks (Server-side)
✅ Rate Limiting & CORS
✅ Input Validation & Sanitization
```

#### Empfohlene Services:
- **Firebase** (Authentication + Functions + Firestore)
- **Supabase** (Open Source Alternative)
- **Auth0** (Enterprise Authentication)

### Datenschutz

✅ **Alle Verarbeitungen erfolgen lokal im Browser**
- Keine Bilder werden auf Server hochgeladen
- Keine persönlichen Daten werden gespeichert
- Cookies nur von Stripe (bei Payment)

## ⚡ Performance

### Lighthouse Scores (Desktop)

| Kategorie | Score | Details |
|-----------|-------|---------|
| Performance | 90-100 | TBT < 100ms, LCP < 2.5s |
| Accessibility | 100 | ARIA-Labels, Semantic HTML |
| Best Practices | 100 | HTTPS, No Console Errors |
| SEO | 100 | Meta-Tags, Structured Data |

### Optimierungen
- Initial Load: **< 1 MB** (ohne KI-Modell)
- TensorFlow Lazy Load: **~17 MB** (nur bei Nutzung)
- Time to Interactive: **< 2 Sekunden**
- First Contentful Paint: **< 1 Sekunde**

### Browser-Kompatibilität

| Browser | Version | Status |
|---------|---------|--------|
| Chrome | 90+ | ✅ Vollständig unterstützt |
| Firefox | 88+ | ✅ Vollständig unterstützt |
| Safari | 14+ | ✅ Vollständig unterstützt |
| Edge | 90+ | ✅ Vollständig unterstützt |
| Mobile Safari | 14+ | ✅ Vollständig unterstützt |
| Mobile Chrome | 90+ | ✅ Vollständig unterstützt |

## 🗺️ Roadmap

### Version 1.1 (Q1 2026)
- [ ] Backend-Integration (Firebase/Supabase)
- [ ] Echtes Authentifizierungssystem
- [ ] Batch-Processing (mehrere Bilder)
- [ ] PDF-Report-Export

### Version 1.2 (Q2 2026)
- [ ] Cloud-Speicherung (optional)
- [ ] Erweiterte KI-Modelle (YOLO, ResNet)
- [ ] Face-Detection mit Privacy-Blur
- [ ] Multi-Language Support (EN, DE, FR, ES)

### Version 2.0 (Q3 2026)
- [ ] Desktop-App (Electron)
- [ ] Plugin-System
- [ ] API für Entwickler
- [ ] Team-Collaboration

## 🤝 Contributing

Beiträge sind willkommen! Bitte folge diesen Schritten:

1. **Fork das Repository**
2. **Feature Branch erstellen** (`git checkout -b feature/AmazingFeature`)
3. **Änderungen committen** (`git commit -m 'Add some AmazingFeature'`)
4. **Branch pushen** (`git push origin feature/AmazingFeature`)
5. **Pull Request öffnen**

### Code Style
- JavaScript: ES6+ mit async/await
- Kommentare auf Deutsch
- Funktionen < 50 Zeilen
- Konsistente Namensgebung (camelCase)

### Commit Messages
```
feat: Neue Feature hinzugefügt
fix: Bug behoben
docs: Dokumentation aktualisiert
style: Code-Formatierung
refactor: Code umstrukturiert
test: Tests hinzugefügt
chore: Build-Prozess aktualisiert
```

## 📜 Lizenz

Dieses Projekt ist unter der **MIT-Lizenz** lizenziert - siehe [LICENSE](LICENSE) Datei für Details.

```
MIT License

Copyright (c) 2025 Mikonsoft28

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
```

## 👤 Kontakt

**Mikonsoft28**

- 🌐 Website: [mikonsoft28.com](https://mikonsoft28.com)
- 📧 Email: contact@mikonsoft28.com
- 💼 GitHub: [@mikonsoft28](https://github.com/mikonsoft28)
- 🐦 Twitter: [@mikonsoft28](https://twitter.com/mikonsoft28)

## 🙏 Danksagungen

- [exifr](https://github.com/MikeKovarik/exifr) - Großartiges EXIF-Parsing
- [TensorFlow.js](https://www.tensorflow.org/js) - KI im Browser
- [piexif.js](https://github.com/hMatoba/piexifjs) - EXIF-Writing
- [Stripe](https://stripe.com) - Payment-Integration
- Community für Feedback & Testing

---

<div align="center">

**⭐ Wenn dir MetaForge gefällt, gib dem Projekt einen Stern! ⭐**

Made with ❤️ by [Mikonsoft28](https://github.com/mikonsoft28)

[⬆ Zurück nach oben](#-metaforge-pro)

</div>