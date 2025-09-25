# Grundlagen – OverTheWire Bandit

## Was ist Bandit?

[OverTheWire](https://overthewire.org/) ist eine Plattform für praktische IT-Security-Challenges, die durch hands-on Aufgaben Grundlagen in Linux, Netzwerken und Cybersecurity vermittelt. Das **Bandit-Wargame** ist speziell für Einsteiger konzipiert und führt systematisch durch essenzielle Linux-Kommandos, Dateisystem-Navigation, Berechtigungskonzepte und grundlegende Security-Tools.

---

## Systemvoraussetzungen

### Empfohlene Umgebung
- **Linux-Distribution** (Ubuntu, Debian, Fedora, Arch, etc.) für optimale Kompatibilität
- **macOS** mit Terminal-Zugang funktioniert ebenfalls gut
- **Windows-Nutzer**: Verwendung der **Windows Subsystem for Linux (WSL)**, Git Bash oder einer Linux-VM

### Erforderliche Tools
- **SSH-Client** (in Unix-basierten Systemen standardmäßig verfügbar)
- **Internetverbindung** für den Zugang zu bandit.labs.overthewire.org
- **Terminal/Shell-Zugang** für die Kommandozeile

### Wichtiger Hinweis für Windows
Windows PowerShell kann bei einigen Levels (besonders Level 25→26) Probleme verursachen. Die **klassische Eingabeaufforderung (cmd)** oder **WSL** werden empfohlen.

---

## Ziel und Spielprinzip

Das Ziel ist es, **von Level 0 bis zum aktuell höchsten Level** zu gelangen. Jedes Level stellt eine spezifische Aufgabe dar:

1. **Passwort finden**: Jedes Level enthält das Passwort für das nächste Level
2. **Skills aufbauen**: Die Schwierigkeit steigt progressiv an
3. **Praktisches Lernen**: Theoretisches Wissen wird direkt in der Praxis angewendet

---

## Typischer Lösungsablauf

1. **Aufgabe lesen** auf [overthewire.org/wargames/bandit](https://overthewire.org/wargames/bandit/)
2. **SSH-Verbindung** zum aktuellen Level herstellen
3. **Umgebung erkunden** mit grundlegenden Linux-Befehlen
4. **Tools und Techniken** anwenden, um das versteckte Passwort zu finden
5. **Verstehen statt kopieren** - die Lösung sollte nachvollziehbar sein
6. **Nächstes Level** mit dem gefundenen Passwort angreifen

---

## Wichtige Lernbereiche

Die Bandit-Levels decken folgende Kernkompetenzen ab:
- **Linux-Dateisystem** und Navigation
- **Dateirechte** und Benutzerberechtigungen
- **Text-Manipulation** und Suche
- **Netzwerk-Grundlagen** und Protokolle
- **Verschlüsselung** und Encoding
- **Git-Versionskontrolle**
- **Shell-Scripting** und Automatisierung
- **Privilege Escalation** Techniken

---

## Hilfreiche Befehle und Ressourcen

**Dokumentation abrufen:**
```bash
man <befehl>        # Manual Page anzeigen
<befehl> --help     # Kurze Hilfe anzeigen
```

**Level-spezifische Hilfe:**
- Jede Aufgabenstellung enthält Hinweise auf relevante Befehle
- **Google** und **Linux-Dokumentation** sind erlaubte Hilfsmittel
- **Experimentieren** ist ausdrücklich erwünscht

---

## Haftungsausschluss und Ethik

### Passwort-Policy
Diese Dokumentation veröffentlicht **niemals Passwörter im Klartext**. Die Walkthroughs führen bis zu der Stelle, an der das Passwort gefunden wird - das eigentliche Passwort muss selbst ermittelt werden.

### Rechtlicher Hinweis
- Diese Lösungen sind **ausschließlich für Bildungszwecke** bestimmt
- Es bestehen **keine offiziellen Verbindungen** zum OverTheWire-Projekt
- Die Dokumentation stellt **persönliche Lösungswege** dar, keine offizielle Anleitung
- **Verantwortungsvoller Umgang** mit erlernten Techniken wird vorausgesetzt

### Lernmotivation
Bandit ist darauf ausgelegt, **ethisches Hacking** und **Defensive Security** zu fördern. Die erlernten Fähigkeiten sollen für den Schutz eigener Systeme und die berufliche Entwicklung in der Cybersecurity eingesetzt werden.
